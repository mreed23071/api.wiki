# Async / SQLAlchemy Best Practices

Common concurrency pitfalls, transaction lifecycle patterns, and query performance optimizations with async SQLAlchemy.

## Quick Navigation

* [Key Concepts](#key-concepts)
* [N+1 Query Problem & Solutions](#n1-query-problem--solutions)
* [Flush vs Commit](#flush-vs-commit)
* [Transaction Management](#transaction-management)
* [Expired ORM Objects & Detached State](#expired-orm-objects--detached-state)
* [Concurrency & Race Conditions](#concurrency--race-conditions)
* [Connection Pool Management](#connection-pool-management)
* [Query Logging & Debugging](#query-logging--debugging)
* [Common Anti-Patterns & Fixes](#common-anti-patterns--fixes)
* [Async Testing Patterns](#async-testing-patterns)

---

## Key Concepts

### 1. Sessions Are Not Concurrency-Safe
`AsyncSession` instances represent an active database connection and transaction state. They must **never** be shared across concurrent async tasks or requests.

```python
# Bad: Global session shared across concurrent async calls
global_session = None

async def init_db():
    global global_session
    global_session = async_sessionmaker()()

async def create_bookmark(message_id: uuid.UUID):
    # Multiple concurrent requests share this session -> Race conditions & protocol errors
    async with global_session.begin():
        ...
```

**Fix:** Bind one session per request lifecycle using FastAPI dependency injection:

```python
# Good: FastAPI dependency scopes a single session per request
@app.post("/bookmarks", response_model=BookmarkRead)
async def create_bookmark(
    body: BookmarkCreate,
    service: MessageServiceDep,  # Injects UnitOfWork with request-scoped session
) -> BookmarkRead:
    view = await service.create_bookmark(body.message_id)
    return BookmarkRead.from_view(view)
```

### 2. Await All Database Operations
Every database interaction against an `AsyncSession` returns a coroutine and requires an explicit `await`.

```python
# Bad: Missing await leaves a coroutine object instead of executing
bookmark = session.get(MessageBookmark, bookmark_id)

# Good: Explicitly awaited
bookmark = await session.get(MessageBookmark, bookmark_id)
```

### 3. Session Lifecycle & Scope
An `AsyncSession` transitions through three states:
1. **Active (Clean):** Instantiated and ready for statements.
2. **In-Transaction:** Transaction started (via `begin()` or automatic first query); locks held.
3. **Closed / Finalized:** Committed, rolled back, or returned to the pool.

---

## N+1 Query Problem & Solutions

**The Problem:** Executing 1 query to fetch parent records, followed by $N$ sequential queries for related child records inside an iteration loop.

```python
# Bad: Generates 1 + N queries (N = number of bookmarks)
bookmarks = await repo.list_for_user(user_id)  # Query 1
for bookmark in bookmarks:
    # Queries 2, 3, 4... N (fails or blocks in async if not eager loaded)
    print(bookmark.message.content)
```

### Solution 1: SQL Join in Repository
Fetch both tables in a single round-trip:

```python
# Single query with explicit JOIN
stmt = (
    select(MessageBookmark, Message)
    .join(Message, MessageBookmark.message_id == Message.id)
    .where(
        MessageBookmark.user_id == user_id,
        MessageBookmark.tenant == self.tenant,
    )
)
result = await session.execute(stmt)
return result.all()
```

### Solution 2: Eager Loading with `selectinload`
Instruct SQLAlchemy to batch-fetch relationships in a secondary `IN (...)` query:

```python
from sqlalchemy.orm import selectinload

stmt = (
    select(MessageBookmark)
    .options(selectinload(MessageBookmark.message))
    .where(
        MessageBookmark.user_id == user_id,
        MessageBookmark.tenant == self.tenant,
    )
)
result = await session.execute(stmt)
return result.scalars().all()
```

### Solution 3: In-Memory Map / Manual Batching

```python
bookmarks = await repo.list_for_user(user_id)
message_ids = [bm.message_id for bm in bookmarks]

# Single batch lookup
messages = await msg_repo.list_by_ids(message_ids)
message_map = {m.id: m for m in messages}

# Stitch entities in domain logic
views = [
    BookmarkView.from_entity(bm, message=message_map.get(bm.message_id))
    for bm in bookmarks
]
```

---

## Flush vs Commit

| Operation | Action | Database Visibility | Transaction State |
| :--- | :--- | :--- | :--- |
| `await session.flush()` | Emits pending SQL (`INSERT`, `UPDATE`, `DELETE`) to the database buffer | Visible only within the active transaction | Open (can be rolled back) |
| `await session.commit()` | Persists all flushed changes permanently | Visible to all other database transactions | Closed / Finalized |

### Using `flush()` to Retrieve Generated IDs
Use `flush()` when subsequent business logic needs database-generated primary keys or defaults without finalizing the transaction:

```python
async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView:
    bookmark = MessageBookmark(
        user_id=self.principal.user_id,
        message_id=message_id,
    )
    # Repository adds to session and flushes
    await self.session.flush()
    
    # bookmark.id is now populated by the database UUID default
    return BookmarkView.from_entity(bookmark)
```

---

## Transaction Management

### Context Managers for Atomic Boundaries
Manage transactions using the UnitOfWork context manager. Avoid manually writing `try/except/commit/rollback` blocks:

```python
# Good: Commits on clean exit, rolls back on exception
async with self.uow.transaction():
    await self.uow.bookmarks.add(bookmark)
    await self.uow.audit_logs.record("BOOKMARK_CREATED")
```

### Nested Transactions (Savepoints)
Use `begin_nested()` to create a database savepoint when a sub-operation may fail without invalidating the parent transaction:

```python
async with session.begin():  # Outer transaction
    await session.add(bookmark)
    
    try:
        async with session.begin_nested():  # SAVEPOINT
            await session.add(telemetry_entry)
            raise ValueError("Telemetry backend down")
    except ValueError:
        # Savepoint rolled back, outer transaction remains valid
        logger.warning("Telemetry recording failed; continuing.")
    
    # Outer transaction commits bookmark successfully
```

---

## Expired ORM Objects & Detached State

By default, SQLAlchemy expires entity attributes upon `commit()`. Accessing an attribute on an expired model outside of an active transaction will raise an `InterfaceError` or trigger unintended queries:

```python
# Problem: ORM model expired after commit
async with session.begin():
    bookmark = await session.get(MessageBookmark, bookmark_id)
    bookmark.is_favorite = True

# Transaction closed here -> bookmark is expired
print(bookmark.created_at)  # May fail or trigger unexpected lazy load
```

**Fix:** Transform entities into immutable DTOs while the session is still active:

```python
async def update_bookmark(self, bookmark_id: uuid.UUID) -> BookmarkView:
    async with self.uow.transaction():
        bookmark = await self.uow.bookmarks.get(bookmark_id)
        bookmark.is_favorite = True
        await self.session.flush()
        # Convert to pure dataclass before leaving transaction boundary
        return BookmarkView.from_entity(bookmark)
```

---

## Concurrency & Race Conditions

Concurrent requests reading and updating the same row simultaneously can overwrite updates (lost update anomaly).

### 1. Atomic SQL Expressions
Delegate simple increments directly to the database:

```python
from sqlalchemy import update

stmt = (
    update(Message)
    .where(Message.id == message_id)
    .values(bookmark_count=Message.bookmark_count + 1)
)
await session.execute(stmt)
```

### 2. Optimistic Locking (Version Tracking)
Use a version column to detect stale writes:

```python
stmt = (
    update(Message)
    .where(
        Message.id == message_id,
        Message.version == current_version,  # Predicate verifies state hasn't changed
    )
    .values(
        bookmark_count=Message.bookmark_count + 1,
        version=Message.version + 1,
    )
)
result = await session.execute(stmt)
if result.rowcount == 0:
    raise ConflictError("Resource was updated by another request. Please retry.")
```

### 3. Pessimistic Locking (`SELECT FOR UPDATE`)
Acquire an exclusive row lock for complex calculations:

```python
stmt = (
    select(Message)
    .where(Message.id == message_id)
    .with_for_update()  # Locks selected rows until transaction commits
)
result = await session.execute(stmt)
message = result.scalar_one()
```

---

## Connection Pool Management

Engines maintain a fixed pool of connections. Holding a connection during non-database operations starves the pool under load.

```python
# Bad: Holding database connection during third-party I/O or long tasks
async def process_bookmark(service: MessageServiceDep):
    async with session.begin():
        bookmark = await session.get(MessageBookmark, id)
        await call_external_payment_gateway()  # Holds DB connection open during network call!
        await session.commit()
```

```python
# Good: Release database session prior to external network calls
async def process_bookmark(service: MessageServiceDep):
    bookmark_view = await service.get_bookmark(id)  # DB connection released immediately
    
    external_id = await call_external_payment_gateway()
    
    await service.record_external_id(bookmark_view.id, external_id)
```

---

## Query Logging & Debugging

Enable SQL engine logging during development to inspect emitted statements, parameter bindings, and execution timing:

```python
import logging

logging.basicConfig()
logging.getLogger("sqlalchemy.engine").setLevel(logging.INFO)
```

**Sample Output:**
```text
INFO sqlalchemy.engine.Engine SELECT message_bookmarks.id, message_bookmarks.user_id 
FROM message_bookmarks 
WHERE message_bookmarks.user_id = $1 AND message_bookmarks.tenant = $2
INFO sqlalchemy.engine.Engine [generated in 0.0012s] ('550e8400-e29b-41d4-a716-446655440000', 'tenant-123')
```

---

## Common Anti-Patterns & Fixes

### 1. Mixing Blocking Sync Calls in Async Coroutines
```python
# Bad: Sync sleep/requests blocks the single-threaded async event loop
async def process_items():
    time.sleep(1)  # Blocks entire application thread

# Good: Async non-blocking equivalent
async def process_items():
    await asyncio.sleep(1)
```

### 2. Accessing Unloaded Relationships Outside the Session
```python
# Bad
async def get_bookmark(self, bookmark_id: uuid.UUID) -> MessageBookmark:
    async with session.begin():
        return await session.get(MessageBookmark, bookmark_id)

bookmark = await get_bookmark(bookmark_id)
print(bookmark.message.content)  # Error: MissingGreenlet / session is closed
```

---

## Async Testing Patterns

```python
import pytest
from app.domains.messaging.models import MessageBookmark
from app.domains.messaging.repository import BookmarkRepository

# 1. Integration test with live async database session
@pytest.mark.asyncio
async def test_create_bookmark_persists(db_session, user_factory, message_factory):
    user = await user_factory.create()
    message = await message_factory.create()
    
    repo = BookmarkRepository(db_session, user.tenant)
    bookmark = MessageBookmark(user_id=user.id, message_id=message.id, tenant=user.tenant)
    
    persisted = await repo.add(bookmark)
    await db_session.commit()
    
    assert persisted.id is not None

# 2. Fast unit test with mocked UnitOfWork
@pytest.mark.asyncio
async def test_service_with_mock_uow(service, mock_uow):
    mock_uow.messages.get.return_value = MagicMock(id="msg-123")
    mock_uow.bookmarks.get_for_user_and_message.return_value = None
    mock_uow.bookmarks.add.return_value = MagicMock(id="bm-123", message_id="msg-123")
    
    result = await service.create_bookmark("msg-123")
    
    assert result.id == "bm-123"
```