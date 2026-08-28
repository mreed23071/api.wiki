# Building a New Route: Step by Step

A complete walkthrough of adding an endpoint to the FastAPI application, from database model to HTTP response.

## Quick Navigation

* [The Big Picture](#the-big-picture)
* [Example: Message Bookmarks](#example-message-bookmarks)
* [Step 1: Database Model](#step-1-database-model)
* [Step 2: Repository](#step-2-repository)
* [Step 3: DTO (Data Transfer Object)](#step-3-dto-data-transfer-object)
* [Step 4: Schemas (HTTP Contract)](#step-4-schemas-http-contract)
* [Step 5: Service (Business Logic)](#step-5-service-business-logic)
* [Step 6: Dependency Injection](#step-6-dependency-injection)
* [Step 7: Route (HTTP Endpoint)](#step-7-route-http-endpoint)
* [Testing It Out](#testing-it-out)
* [Checklist: Did You Cover Everything?](#checklist-did-you-cover-everything)
* [Common Patterns & Gotchas](#common-patterns--gotchas)

---

## The Big Picture

Data flows through the application in one direction: from HTTP request to response. Each layer has a single responsibility, which keeps the code testable, reusable, and easy to change:

```mermaid
flowchart TD
    Req["HTTP Request (JSON)"] --> Route["Route Handler (FastAPI)<br/>• Receives input<br/>• Delegates to service"]
    Route --> Svc["Service (Business Logic)<br/>• Validates rules<br/>• Calls repositories via UnitOfWork"]
    Svc --> UoW["UnitOfWork (Transaction Control)<br/>• Manages database session and commit/rollback"]
    UoW --> Repo["Repository (Database Queries)<br/>• Executes SQL via ORM<br/>• Returns ORM objects"]
    Repo --> ORM["ORM Model (Database Row)<br/>• Carries session state<br/>• Converts to DTO"]
    ORM --> DTO["DTO (Domain Data Transfer)<br/>• Clean, independent copy<br/>• Converts to Schema"]
    DTO --> Schema["Schema (HTTP Contract)<br/>• Validates output<br/>• Serializes to JSON"]
    Schema --> Res["HTTP Response (JSON)"]
```

**Key Principle:** Each layer only communicates with the layer directly above or below it.

---

## Example: Message Bookmarks

This guide builds a simple feature: users can bookmark messages to save them for later. This example covers all essential patterns: reading, creating, deleting, and dependency wiring.

* `GET /bookmarks` — List bookmarks for the authenticated user
* `POST /bookmarks` — Create a bookmark
* `DELETE /bookmarks/{bookmark_id}` — Remove a bookmark

The same flow applies to any new route.

---

## Step 1: Database Model

Define the database model first. This establishes what data is stored and its relationships.

**File:** `src/app/domains/messaging/models.py`

Add this class to the file (alongside existing models like `Message`):

```python
from datetime import UTC, datetime
import uuid
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column

class MessageBookmark(Base):
    """A message saved by a user for later reference."""

    __tablename__ = "message_bookmarks"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id"), nullable=False)
    message_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("messages.id"), nullable=False)
    created_at: Mapped[datetime] = mapped_column(default=lambda: datetime.now(UTC))
    updated_at: Mapped[datetime] = mapped_column(
        default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
    )
```

**Why these fields?**
* `id`: Every row needs a unique identifier for deletion.
* `user_id`: Who owns this bookmark (enforced by the foreign key).
* `message_id`: Which message was bookmarked.
* `created_at` / `updated_at`: Audit trail; useful for sorting.

**What's happening:**
`Mapped[uuid.UUID]` tells SQLAlchemy the column type. `ForeignKey(...)` ensures that only existing messages and users can be bookmarked. `Base` is the SQLAlchemy declarative base already in use.

---

## Step 2: Repository

The repository handles database queries for bookmarks. It's a method on the `UnitOfWork`, so other layers access bookmarks through the UoW.

**File:** `src/app/domains/uow.py`

Add a bookmarks repository to the `UnitOfWork` class (where users, messages, etc. already exist):

```python
class UnitOfWork:
    """Manages all repositories for one request."""

    def __init__(self, session: AsyncSession, tenant: UUID):
        self.session = session
        self.tenant = tenant
        self.users = UserRepository(session, tenant)
        self.messages = MessageRepository(session, tenant)
        self.bookmarks = BookmarkRepository(session, tenant)  # <- Added
```

Now add the `BookmarkRepository` class to the messaging module's repository file. Create the file if it doesn't exist:

**File:** `src/app/domains/messaging/repository.py`

```python
from typing import Sequence
import uuid
from sqlalchemy import select, delete
from sqlalchemy.ext.asyncio import AsyncSession
from app.domains.messaging.models import MessageBookmark

class BookmarkRepository:
    """Database access for message bookmarks."""

    def __init__(self, session: AsyncSession, tenant: UUID):
        self.session = session
        self.tenant = tenant

    async def list_for_user(self, user_id: uuid.UUID) -> Sequence[MessageBookmark]:
        """Fetch all bookmarks for a user, newest first."""
        stmt = (
            select(MessageBookmark)
            .where(MessageBookmark.user_id == user_id)
            .order_by(MessageBookmark.created_at.desc())
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()

    async def add(self, bookmark: MessageBookmark) -> MessageBookmark:
        """Create a bookmark."""
        self.session.add(bookmark)
        await self.session.flush()
        return bookmark

    async def get(self, bookmark_id: uuid.UUID) -> MessageBookmark | None:
        """Fetch one bookmark by id."""
        return await self.session.get(MessageBookmark, bookmark_id)

    async def remove(self, bookmark: MessageBookmark) -> None:
        """Delete a bookmark."""
        await self.session.delete(bookmark)
```

**Pattern note:**
Every repository method is async (uses `await`). `select()` builds queries. `order_by(created_at.desc())` sorts them. `flush()` pushes the change to the database but doesn't commit yet — the service decides when to commit.

---

## Step 3: DTO (Data Transfer Object)

DTOs are how the domain layer (service) talks to the HTTP layer (route). They're plain Python objects — no database state, no dependencies. They carry data between layers.

**File:** `src/app/domains/messaging/dto.py`

Add a DTO for a bookmark view:

```python
from datetime import datetime
from dataclasses import dataclass
import uuid
from app.domains.messaging.models import MessageBookmark

@dataclass
class BookmarkView:
    """A bookmark as the domain layer sees it."""

    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime

    @classmethod
    def from_entity(cls, bookmark: MessageBookmark) -> BookmarkView:
        """Build from an ORM object."""
        return cls(
            id=bookmark.id,
            user_id=bookmark.user_id,
            message_id=bookmark.message_id,
            created_at=bookmark.created_at,
        )
```

**Why a separate DTO?**
The ORM object carries database session state and can trigger lazy-loading unexpectedly. The DTO is a clean, independent snapshot. If the database schema changes, the model and conversion logic update without breaking routes or services.

---

## Step 4: Schemas (HTTP Contract)

Schemas define what the API sends and receives. They're Pydantic models that validate input and serialize output to JSON.

**File:** `src/app/api/v1/schemas/messaging.py`

Add response and input schemas:

```python
from datetime import datetime
from typing import Annotated
import uuid
from pydantic import BaseModel, ConfigDict, Field
from app.domains.messaging.dto import BookmarkView

class BookmarkRead(BaseModel):
    """A bookmark in the HTTP response."""

    model_config = ConfigDict(from_attributes=True)

    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime

    @classmethod
    def from_view(cls, view: BookmarkView) -> BookmarkRead:
        """Convert DTO to HTTP response."""
        return cls(
            id=view.id,
            user_id=view.user_id,
            message_id=view.message_id,
            created_at=view.created_at,
        )

class BookmarkCreate(BaseModel):
    """Input for creating a bookmark."""

    message_id: uuid.UUID = Field(description="The message to bookmark.")
```

**Validation in action:**
When a client sends a `POST` with `{"message_id": "not-a-uuid"}`, Pydantic rejects it with a `422 Unprocessable Entity`. When the route returns a `BookmarkRead`, Pydantic serializes it to JSON and sets the response headers.

---

## Step 5: Service (Business Logic)

The service implements business logic for the feature. It doesn't know about HTTP or raw SQL — it only knows about domain models, validation, and workflows.

**File:** `src/app/domains/messaging/service.py`

Add bookmark methods to the `MessageService` class:

```python
class MessageService:
    """Browsing and managing messages."""

    def __init__(self, uow: UnitOfWork, principal: Principal) -> None:
        self.uow = uow
        self.principal = principal

    async def list_my_bookmarks(self) -> list[BookmarkView]:
        """List messages I've bookmarked, newest first."""
        bookmarks = await self.uow.bookmarks.list_for_user(
            self.principal.user_id
        )
        return [BookmarkView.from_entity(b) for b in bookmarks]

    async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView:
        """Bookmark a message for later reference."""
        # Verify the message exists
        message = await self.uow.messages.get(message_id)
        if message is None:
            raise NotFoundError("Message not found.", details={"message_id": str(message_id)})

        # Check if already bookmarked
        existing = await self.uow.bookmarks.get_for_user_and_message(
            self.principal.user_id, message_id
        )
        if existing is not None:
            raise ConflictError(
                "You've already bookmarked this message.",
                details={"message_id": str(message_id)},
            )

        async with self.uow.transaction():
            bookmark = await self.uow.bookmarks.add(
                MessageBookmark(
                    user_id=self.principal.user_id,
                    message_id=message_id,
                )
            )
        return BookmarkView.from_entity(bookmark)

    async def delete_bookmark(self, bookmark_id: uuid.UUID) -> None:
        """Remove a bookmark."""
        bookmark = await self._require_bookmark(bookmark_id)
        async with self.uow.transaction():
            await self.uow.bookmarks.remove(bookmark)

    async def _require_bookmark(self, bookmark_id: uuid.UUID) -> MessageBookmark:
        """Fetch a bookmark, or raise NotFoundError."""
        bookmark = await self.uow.bookmarks.get(bookmark_id)
        if bookmark is None or bookmark.user_id != self.principal.user_id:
            raise NotFoundError("Bookmark not found.", details={"bookmark_id": str(bookmark_id)})
        return bookmark
```

**Transaction control:**
`async with self.uow.transaction():` wraps write operations. On an unhandled exception, it rolls back automatically. On clean exit, it commits.

**Also update the repository:**
The service calls `get_for_user_and_message()`. Add this method to `BookmarkRepository` in `src/app/domains/messaging/repository.py`:

```python
async def get_for_user_and_message(
    self, user_id: uuid.UUID, message_id: uuid.UUID
) -> MessageBookmark | None:
    """Fetch a bookmark by user and message, or None if not found."""
    stmt = select(MessageBookmark).where(
        MessageBookmark.user_id == user_id,
        MessageBookmark.message_id == message_id,
    )
    result = await self.session.execute(stmt)
    return result.scalar_one_or_none()
```

---

## Step 6: Dependency Injection

This is where FastAPI resolves and injects dependencies when routes execute.

**File:** `src/app/api/deps.py`

The `MessageService` is already wired up. If this were a brand new service, it would be configured like this:

```python
def get_message_service(
    uow: UowDep,
    principal: CurrentPrincipal,
) -> MessageService:
    """Browsing and managing messages."""
    return MessageService(uow, principal)

MessageServiceDep = Annotated[MessageService, Depends(get_message_service)]
```

*In unit/integration tests, `get_message_service` can be overridden via `app.dependency_overrides` with a mock or test instance.*

---

## Step 7: Route (HTTP Endpoint)

Routes are kept thin: parse inputs, call service methods, and return serialized response schemas.

**File:** `src/app/api/v1/routes/messages.py`

```python
import uuid
from fastapi import APIRouter, status
from app.api.deps import MessageServiceDep
from app.api.v1.schemas.messaging import BookmarkRead, BookmarkCreate

router = APIRouter(prefix="/bookmarks", tags=["messaging"])

@router.get(
    "",
    response_model=list[BookmarkRead],
    summary="List my bookmarked messages",
)
async def list_my_bookmarks(service: MessageServiceDep) -> list[BookmarkRead]:
    return [
        BookmarkRead.from_view(view)
        for view in await service.list_my_bookmarks()
    ]

@router.post(
    "",
    response_model=BookmarkRead,
    status_code=status.HTTP_201_CREATED,
    summary="Bookmark a message",
)
async def create_bookmark(
    body: BookmarkCreate, service: MessageServiceDep
) -> BookmarkRead:
    view = await service.create_bookmark(body.message_id)
    return BookmarkRead.from_view(view)

@router.delete(
    "/{bookmark_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="Remove a bookmark",
)
async def delete_bookmark(
    bookmark_id: uuid.UUID, service: MessageServiceDep
) -> None:
    await service.delete_bookmark(bookmark_id)
```

**Status codes:**
* `200 OK` (default): Successful GET or mutations returning updated resources.
* `201 Created`: Resource successfully created.
* `204 No Content`: Successful DELETE with no response body.

**Wire router into the application:**
In `src/app/main.py`:

```python
from app.api.v1.routes import messages

app.include_router(messages.router)
```

---

## Testing It Out

Start the local server:

```bash
uvicorn src.app.main:app --reload
```

Test endpoints using `curl` or access the auto-generated Swagger documentation at `http://localhost:8000/docs`:

```bash
# Create a bookmark
curl -X POST http://localhost:8000/bookmarks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"message_id": "550e8400-e29b-41d4-a716-446655440000"}'

# List bookmarks
curl http://localhost:8000/bookmarks \
  -H "Authorization: Bearer TOKEN"

# Delete a bookmark
curl -X DELETE http://localhost:8000/bookmarks/550e8400-e29b-41d4-a716-446655440000 \
  -H "Authorization: Bearer TOKEN"
```

### Writing Automated Tests

**File:** `tests/unit/domains/messaging/test_bookmarks.py`

```python
import pytest
from app.domains.messaging.service import MessageService
from app.core.errors import NotFoundError, ConflictError

@pytest.mark.asyncio
async def test_create_bookmark(message_service, message_factory):
    message = message_factory()
    bookmark = await message_service.create_bookmark(message.id)
    assert bookmark.message_id == message.id
    assert bookmark.user_id == message_service.principal.user_id

@pytest.mark.asyncio
async def test_cannot_bookmark_twice(message_service, message_factory):
    message = message_factory()
    await message_service.create_bookmark(message.id)
    with pytest.raises(ConflictError):
        await message_service.create_bookmark(message.id)

@pytest.mark.asyncio
async def test_list_my_bookmarks(message_service, message_factory):
    msg1 = message_factory()
    msg2 = message_factory()
    await message_service.create_bookmark(msg1.id)
    await message_service.create_bookmark(msg2.id)
    bookmarks = await message_service.list_my_bookmarks()
    assert len(bookmarks) == 2
```

---

## Checklist: Did You Cover Everything?

* [x] **Database Model** in `models.py` — Table definitions and relationships
* [x] **Repository** in `repository.py` — DB access queries
* [x] **DTO** in `dto.py` — Domain data boundary
* [x] **Schemas** in `schemas/` — HTTP request/response validation contracts
* [x] **Service** in `service.py` — Business rules and transaction orchestration
* [x] **Dependencies** in `deps.py` — FastAPI service injection
* [x] **Routes** in `routes/` — HTTP route definitions and status codes
* [x] **Router Mounting** in `main.py` — App inclusion
* [x] **Automated Tests** — Unit and integration tests

---

## Common Patterns & Gotchas

### Pagination
For endpoints returning collections, use the standard pagination wrapper:

```python
# Service layer
async def list_my_bookmarks_page(self, page: PageParams) -> Paginated[BookmarkView]:
    result = await self.uow.bookmarks.list_for_user_page(
        self.principal.user_id, page
    )
    return Paginated(
        items=[BookmarkView.from_entity(b) for b in result.items],
        total=result.total,
        params=result.params,
    )

# Route layer
@router.get("", response_model=Page[BookmarkRead])
async def list_my_bookmarks(
    service: MessageServiceDep,
    page: PageParamsDep,
) -> Page[BookmarkRead]:
    paginated = await service.list_my_bookmarks_page(page)
    return Page(
        items=[BookmarkRead.from_view(v) for v in paginated.items],
        total=paginated.total,
        limit=paginated.params.limit,
        offset=paginated.params.offset,
    )
```

### Tenant Isolation
Filter by tenant context across all repositories:

```python
async def list_for_user(self, user_id: uuid.UUID) -> Sequence[MessageBookmark]:
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,  # <- Always enforce tenant isolation
        )
        .order_by(MessageBookmark.created_at.desc())
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

### Error Handling
Raise core domain exceptions directly in services. FastAPI exception handlers will map them to HTTP responses:

```python
# In service layer:
if not message:
    raise NotFoundError("Message not found.", details={"message_id": str(message_id)})
```

### Transactions
Wrap database writes in transactions; omit transaction blocks for pure reads:

```python
# Write: explicitly wrapped
async with self.uow.transaction():
    bookmark = await self.uow.bookmarks.add(...)

# Read: unwrapped
bookmarks = await self.uow.bookmarks.list_for_user(...)
```