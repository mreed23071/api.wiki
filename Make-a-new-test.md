# Testing: Practical Guide

A complete walkthrough of writing, running, and debugging tests across unit and integration layers.

## Quick Navigation

* [Quick Start](#quick-start)
* [Writing Your First Test](#writing-your-first-test)
* [Running the Test](#running-the-test)
* [Test Anatomy: Arrange-Act-Assert](#test-anatomy-arrange-act-assert)
* [Testing Error Cases](#testing-error-cases)
* [Testing with Real Database (Integration Tests)](#testing-with-real-database-integration-tests)
* [Using Fixtures vs Creating Data Inline](#using-fixtures-vs-creating-data-inline)
* [Debugging a Failing Test](#debugging-a-failing-test)
* [Common Assertions](#common-assertions)
* [Test File Structure](#test-file-structure)
* [conftest.py: Shared Fixtures](#conftestpy-shared-fixtures)
* [Running Tests in Bulk](#running-tests-in-bulk)
* [Tips for Good Tests](#tips-for-good-tests)
* [Example: A Complete Test File](#example-a-complete-test-file)

---

## Quick Start

```bash
# Run all tests
pytest

# Run tests in one file
pytest tests/unit/domains/messaging/test_service.py

# Run one test
pytest tests/unit/domains/messaging/test_service.py::test_create_bookmark

# Run with verbose output (shows print statements)
pytest -v -s

# Run and stop at first failure
pytest -x

# Run only recently failed tests
pytest --lf
```

---

## Writing Your First Test

### Step 1: Create the Test File

**File:** `tests/unit/domains/messaging/test_bookmarks.py`

```python
import pytest
from unittest.mock import AsyncMock, MagicMock
from app.domains.messaging.service import MessageService
from app.core.errors import NotFoundError
```

### Step 2: Create Fixtures for Dependencies

A fixture is a reusable test object. Instead of recreating setup logic in every test, define it once:

```python
@pytest.fixture
def mock_uow():
    """Mock the UnitOfWork so we don't need a database."""
    uow = MagicMock()
    uow.bookmarks = AsyncMock()
    uow.messages = AsyncMock()
    return uow

@pytest.fixture
def principal():
    """A fake authenticated principal for testing."""
    return MagicMock(user_id="test-user-123", tenant="test-tenant-456")

@pytest.fixture
def service(mock_uow, principal):
    """Create a MessageService with mocked dependencies."""
    return MessageService(mock_uow, principal)
```

### Step 3: Write the Test Case

```python
@pytest.mark.asyncio
async def test_create_bookmark_success(service, mock_uow):
    """Test that creating a bookmark works when the message exists."""
    
    # 1. Arrange: Configure mocks with expected return values
    mock_message = MagicMock(id="msg-123")
    mock_uow.messages.get.return_value = mock_message
    mock_uow.bookmarks.get_for_user_and_message.return_value = None
    mock_uow.bookmarks.add.return_value = MagicMock(
        id="bookmark-123",
        user_id="test-user-123",
        message_id="msg-123",
    )
    
    # 2. Act: Call the service method
    result = await service.create_bookmark("msg-123")
    
    # 3. Assert: Validate return values
    assert result.message_id == "msg-123"
    assert result.user_id == "test-user-123"
    
    # 4. Verify: Validate internal interactions
    mock_uow.messages.get.assert_called_once_with("msg-123")
```

---

## Running the Test

Execute the targeted test:

```bash
pytest tests/unit/domains/messaging/test_bookmarks.py::test_create_bookmark_success
```

**Expected output:**

```text
tests/unit/domains/messaging/test_bookmarks.py::test_create_bookmark_success PASSED
```

---

## Test Anatomy: Arrange-Act-Assert

Every unit and integration test follows this standard three-phase structure:

```python
@pytest.mark.asyncio
async def test_something(service, mock_uow):
    # ARRANGE: Set up initial state and mock returns
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    
    # ACT: Execute the code under test
    result = await service.create_bookmark("msg-123")
    
    # ASSERT: Verify output and state changes
    assert result.message_id == "msg-123"
```

---

## Testing Error Cases

```python
@pytest.mark.asyncio
async def test_create_bookmark_message_not_found(service, mock_uow):
    """Test that an error is raised if the target message doesn't exist."""
    
    # ARRANGE: Mock repository returning None (message not found)
    mock_uow.messages.get.return_value = None
    
    # ACT & ASSERT: Expect specific domain exception
    with pytest.raises(NotFoundError) as exc_info:
        await service.create_bookmark("nonexistent")
    
    # Validate error details
    assert "Message not found" in str(exc_info.value)
```

---

## Testing with Real Database (Integration Tests)

Integration tests verify SQL generation, transaction rollbacks, and database constraints against a real database instance instead of mocks.

**File:** `tests/integration/test_bookmark_repository.py`

```python
import uuid
import pytest
from app.domains.messaging.repository import BookmarkRepository
from app.domains.messaging.models import MessageBookmark, Message, User

@pytest.fixture
async def db_session():
    """Get a real database session for testing.
    
    The conftest.py fixture handles transaction rollback/cleanup automatically.
    """
    async with get_async_session() as session:
        yield session

@pytest.mark.asyncio
async def test_list_bookmarks_ordered_by_date(db_session):
    """Test that bookmarks are returned newest first."""
    
    # ARRANGE: Seed test rows into the database
    user = User(id=uuid.uuid4(), email="test@example.com", full_name="Test")
    message1 = Message(id=uuid.uuid4(), content="First")
    message2 = Message(id=uuid.uuid4(), content="Second")
    
    db_session.add_all([user, message1, message2])
    await db_session.commit()
    
    bookmark1 = MessageBookmark(user_id=user.id, message_id=message1.id)
    bookmark2 = MessageBookmark(user_id=user.id, message_id=message2.id)
    db_session.add_all([bookmark1, bookmark2])
    await db_session.commit()
    
    # ACT: Query via the repository
    repo = BookmarkRepository(db_session, user.tenant)
    results = await repo.list_for_user(user.id)
    
    # ASSERT: Validate sort ordering
    assert len(results) == 2
    assert results[0].id == bookmark2.id  # Newest record
    assert results[1].id == bookmark1.id  # Oldest record
```

> **Key Rule:** Unit tests use `mock_uow` (fast, in-memory isolation); integration tests use `db_session` (real database, schema validation).

---

## Using Fixtures vs Creating Data Inline

### Option 1: Fixture (Reusable)
*Use when multiple tests require the exact same baseline data.*

```python
@pytest.fixture
def user():
    return User(id=uuid.uuid4(), email="test@example.com", full_name="Test")

@pytest.mark.asyncio
async def test_one(db_session, user):
    ...

@pytest.mark.asyncio
async def test_two(db_session, user):
    ...
```

### Option 2: Inline Setup (Explicit)
*Use when a test requires unique variations or when explicit context in the test body aids readability.*

```python
@pytest.mark.asyncio
async def test_something(db_session):
    user = User(id=uuid.uuid4(), email="test@example.com", full_name="Test")
    db_session.add(user)
    await db_session.commit()
    
    # Test implementation...
```

---

## Debugging a Failing Test

### 1. Run Verbose Mode
```bash
pytest tests/unit/domains/messaging/test_bookmarks.py::test_create_bookmark_success -v
```

### 2. Print Debugging
Add print statements and pass `-s` to prevent pytest from capturing stdout:

```python
@pytest.mark.asyncio
async def test_create_bookmark_success(service, mock_uow):
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    
    result = await service.create_bookmark("msg-123")
    
    print(f"Result: {result}")
    print(f"Result type: {type(result)}")
    assert result.message_id == "msg-123"
```

```bash
pytest tests/unit/domains/messaging/test_bookmarks.py::test_create_bookmark_success -v -s
```

### 3. Interactive Debugger (`breakpoint()`)

```python
@pytest.mark.asyncio
async def test_create_bookmark_success(service, mock_uow):
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    
    breakpoint()  # Execution pauses here
    
    result = await service.create_bookmark("msg-123")
    assert result.message_id == "msg-123"
```

Run with standard IO enabled:

```bash
pytest tests/unit/domains/messaging/test_bookmarks.py::test_create_bookmark_success -v -s
```

**Common Pdb Commands:**
* `n` — Execute next line
* `s` — Step into current function
* `c` — Continue execution until next breakpoint
* `p <variable>` — Print variable value
* `pp <expression>` — Pretty-print expression

### 4. Inspect Mock Call History

```python
@pytest.mark.asyncio
async def test_create_bookmark_success(service, mock_uow):
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    
    result = await service.create_bookmark("msg-123")
    
    # Inspect all arguments passed to mocks
    print(mock_uow.messages.get.call_args_list)
    print(mock_uow.bookmarks.add.call_args_list)
```

---

## Common Assertions

```python
# Equality
assert result == expected
assert result.id == "123"

# Type validation
assert isinstance(result, BookmarkView)

# Collection inclusion
assert "error" in error_message
assert result in expected_list

# Mock call verification
mock_uow.messages.get.assert_called_once_with("msg-123")
mock_uow.messages.get.assert_not_called()
assert mock_uow.messages.get.call_count == 2

# Exception validation
with pytest.raises(NotFoundError):
    await service.create_bookmark("nonexistent")

# None checks
assert result is None
assert result is not None
```

---

## Test File Structure

```text
tests/
├── unit/                           # Fast execution, fully mocked dependencies
│   └── domains/
│       └── messaging/
│           ├── test_service.py     # Unit tests for MessageService
│           ├── test_repository.py  # Unit tests for BookmarkRepository
│           └── test_models.py      # Unit tests for domain models
│
├── integration/                    # Slower execution, connects to test database
│   ├── test_message_flow.py
│   └── test_bookmark_queries.py
│
├── factories/                      # Reusable factory-boy / model generators
│   ├── __init__.py
│   └── messaging.py
│
├── conftest.py                     # Root-level shared fixtures
└── fixtures/                       # Static seed data (SQL, JSON)
    └── messages.sql
```

---

## conftest.py: Shared Fixtures

Fixtures defined in `conftest.py` are automatically discovered by pytest without needing explicit imports.

**File:** `tests/conftest.py`

```python
import asyncio
import pytest
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker
from app.core.database import Base

@pytest.fixture(scope="session")
def event_loop():
    """Create an instance of the default event loop for each test case."""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
async def db_session():
    """Create a fresh in-memory database session for each integration test."""
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
    
    async with async_session() as session:
        yield session
    
    await engine.dispose()
```

---

## Running Tests in Bulk

```bash
# Run the complete test suite
pytest

# Run all unit tests only
pytest tests/unit/

# Run tests matching a keyword expression
pytest -k bookmark

# Identify the 10 slowest test executions
pytest --durations=10

# Generate HTML code coverage report
pytest --cov=src/app --cov-report=html
# Open htmlcov/index.html to view coverage breakdown
```

---

## Tips for Good Tests

* **Target one assertion concept per test:** Tests should fail for a single clear reason.
* **Use descriptive test names:** `test_create_bookmark_duplicate_raises_conflict` is significantly easier to triage than `test_bookmark_2`.
* **Rely on fixtures over class-based setup:** Pytest fixtures are composable, explicitly scoped, and avoid hidden inheritance state.
* **Keep tests strictly independent:** Never rely on state mutation from a previous test run.
* **Mock external boundaries, not the subject under test:**
  ```python
  # Correct: Mock the dependency (repository/UoW)
  service = MessageService(mock_uow, principal)
  result = await service.create_bookmark("msg-123")

  # Incorrect: Mocking the service under test invalidates the test logic
  service = MagicMock()
  result = service.create_bookmark("msg-123")
  ```

---

## Example: A Complete Test File

**File:** `tests/unit/domains/messaging/test_service.py`

```python
import pytest
from unittest.mock import AsyncMock, MagicMock
from app.domains.messaging.service import MessageService
from app.core.errors import NotFoundError, ConflictError

@pytest.fixture
def mock_uow():
    uow = MagicMock()
    uow.bookmarks = AsyncMock()
    uow.messages = AsyncMock()
    return uow

@pytest.fixture
def principal():
    return MagicMock(user_id="user-123", tenant="tenant-456")

@pytest.fixture
def service(mock_uow, principal):
    return MessageService(mock_uow, principal)

# ----------------------------------------------------------------------
# Happy Path Tests
# ----------------------------------------------------------------------

@pytest.mark.asyncio
async def test_create_bookmark_success(service, mock_uow):
    """Creating a bookmark succeeds when target message exists."""
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    mock_uow.bookmarks.get_for_user_and_message.return_value = None
    mock_uow.bookmarks.add.return_value = MagicMock(
        id="bm-123",
        user_id="user-123",
        message_id="msg-123",
    )
    
    result = await service.create_bookmark("msg-123")
    
    assert result.message_id == "msg-123"

@pytest.mark.asyncio
async def test_list_my_bookmarks(service, mock_uow):
    """Listing bookmarks returns records scoped to the requesting user."""
    bookmarks = [
        MagicMock(id="bm-1", user_id="user-123"),
        MagicMock(id="bm-2", user_id="user-123"),
    ]
    mock_uow.bookmarks.list_for_user.return_value = bookmarks
    
    result = await service.list_my_bookmarks()
    
    assert len(result) == 2

# ----------------------------------------------------------------------
# Error Handling Tests
# ----------------------------------------------------------------------

@pytest.mark.asyncio
async def test_create_bookmark_message_not_found(service, mock_uow):
    """Creating bookmark fails if the message record does not exist."""
    mock_uow.messages.get.return_value = None
    
    with pytest.raises(NotFoundError):
        await service.create_bookmark("nonexistent")

@pytest.mark.asyncio
async def test_create_bookmark_duplicate_raises_conflict(service, mock_uow):
    """Creating a duplicate bookmark raises ConflictError."""
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    mock_uow.bookmarks.get_for_user_and_message.return_value = MagicMock()
    
    with pytest.raises(ConflictError):
        await service.create_bookmark("msg-123")
```

### Execution Output

```bash
pytest tests/unit/domains/messaging/test_service.py -v
```

```text
tests/unit/domains/messaging/test_service.py::test_create_bookmark_success PASSED
tests/unit/domains/messaging/test_service.py::test_list_my_bookmarks PASSED
tests/unit/domains/messaging/test_service.py::test_create_bookmark_message_not_found PASSED
tests/unit/domains/messaging/test_service.py::test_create_bookmark_duplicate_raises_conflict PASSED

====== 4 passed in 0.05s ======
```