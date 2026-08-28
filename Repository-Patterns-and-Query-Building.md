# Repository Patterns & Query Building

How to construct efficient database queries, enforce tenant boundaries, and structure repository layers cleanly using SQLAlchemy and AsyncSession.

## Quick Navigation

* [What is a Repository?](#what-is-a-repository)
* [Repository Structure](#repository-structure)
* [Building Queries with SQLAlchemy](#building-queries-with-sqlalchemy)
* [Common Query Patterns](#common-query-patterns)
  * [Fetch One by ID](#fetch-one-by-id)
  * [Fetch All Scoped to User](#fetch-all-scoped-to-user)
  * [Multi-Column Filters](#multi-column-filters)
  * [Paginated Queries](#paginated-queries)
  * [Count Queries](#count-queries)
  * [Aggregates (Sum, Avg)](#aggregates-sum-avg)
  * [Joining Tables](#joining-tables)
* [Advanced Query Building](#advanced-query-building)
  * [OR Conditions & Case-Insensitive Search](#or-conditions--case-insensitive-search)
  * [IN Clauses](#in-clauses)
  * [Date Range Filtering](#date-range-filtering)
* [Method Design Principles](#method-design-principles)
* [Performance & Optimization](#performance--optimization)
* [Testing Repositories](#testing-repositories)
* [Anti-Patterns & Common Pitfalls](#anti-patterns--common-pitfalls)

---

## What is a Repository?

A repository is a focused data-access gateway. It encapsulates SQL generation, schema mapping, and raw database sessions. Repositories must **never** hold business rules or validation logic—they strictly execute queries.

```python
# Bad: Business logic leaked into the repository
async def create_bookmark_if_not_duplicate(self, user_id, message_id):
    existing = await self.get_for_user_and_message(user_id, message_id)
    if existing:
        return None  # Business rule handling belongs in the Service layer
    return await self.add(...)

# Good: Repository strictly executes the mutation
async def add(self, bookmark: MessageBookmark) -> MessageBookmark:
    self.session.add(bookmark)
    await self.session.flush()
    return bookmark
```

---

## Repository Structure

Every repository class follows this baseline:

```python
from typing import Sequence
import uuid
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.domains.messaging.models import MessageBookmark

class BookmarkRepository:
    """Database access layer for message bookmarks."""

    def __init__(self, session: AsyncSession, tenant: uuid.UUID) -> None:
        self.session = session
        self.tenant = tenant  # Enforces multi-tenant isolation

    async def add(self, bookmark: MessageBookmark) -> MessageBookmark:
        """Persist a new bookmark entity."""
        self.session.add(bookmark)
        await self.session.flush()
        return bookmark

    async def get(self, bookmark_id: uuid.UUID) -> MessageBookmark | None:
        """Fetch a single bookmark by primary key."""
        return await self.session.get(MessageBookmark, bookmark_id)

    async def list_for_user(self, user_id: uuid.UUID) -> Sequence[MessageBookmark]:
        """Fetch all bookmarks belonging to a user within the active tenant."""
        stmt = (
            select(MessageBookmark)
            .where(
                MessageBookmark.user_id == user_id,
                MessageBookmark.tenant == self.tenant,
            )
            .order_by(MessageBookmark.created_at.desc())
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()

    async def remove(self, bookmark: MessageBookmark) -> None:
        """Delete an existing bookmark entity."""
        await self.session.delete(bookmark)
```

---

## Building Queries with SQLAlchemy

Constructing statements follows a predictable lifecycle:

```python
from sqlalchemy import select

# 1. Initialize statement
stmt = select(MessageBookmark)

# 2. Add filters
stmt = stmt.where(MessageBookmark.user_id == user_id)

# 3. Apply sorting
stmt = stmt.order_by(MessageBookmark.created_at.desc())

# 4. Execute via AsyncSession
result = await self.session.execute(stmt)

# 5. Extract scalar models
bookmarks = result.scalars().all()
```

Or expressed as a single fluent chain:

```python
stmt = (
    select(MessageBookmark)
    .where(
        MessageBookmark.user_id == user_id,
        MessageBookmark.tenant == self.tenant,
    )
    .order_by(MessageBookmark.created_at.desc())
)
result = await self.session.execute(stmt)
return result.scalars().all()
```

---

## Common Query Patterns

### Fetch One by ID
Primary key lookups bypass statement compilation and leverage identity maps when possible:

```python
async def get(self, bookmark_id: uuid.UUID) -> MessageBookmark | None:
    """Fetch a single bookmark by primary key."""
    return await self.session.get(MessageBookmark, bookmark_id)
```

### Fetch All Scoped to User
Always sort records explicitly to ensure deterministic result ordering:

```python
async def list_for_user(self, user_id: uuid.UUID) -> Sequence[MessageBookmark]:
    """Fetch all bookmarks for a user, ordered newest first."""
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
        )
        .order_by(MessageBookmark.created_at.desc())
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

### Multi-Column Filters
Multiple comma-separated arguments in `.where()` evaluate with boolean `AND`:

```python
async def get_for_user_and_message(
    self, user_id: uuid.UUID, message_id: uuid.UUID
) -> MessageBookmark | None:
    """Fetch a specific bookmark using compound criteria."""
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.message_id == message_id,
            MessageBookmark.tenant == self.tenant,
        )
    )
    result = await self.session.execute(stmt)
    return result.scalar_one_or_none()
```

### Paginated Queries
Always apply `.order_by()` prior to `.limit()` and `.offset()`:

```python
async def list_for_user_paginated(
    self, user_id: uuid.UUID, limit: int, offset: int
) -> Sequence[MessageBookmark]:
    """Fetch a paginated slice of bookmarks."""
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
        )
        .order_by(MessageBookmark.created_at.desc())
        .limit(limit)
        .offset(offset)
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

### Count Queries

```python
from sqlalchemy import func

async def count_for_user(self, user_id: uuid.UUID) -> int:
    """Count total bookmarks for a user."""
    stmt = (
        select(func.count())
        .select_from(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
        )
    )
    result = await self.session.execute(stmt)
    return result.scalar() or 0
```

### Aggregates (Sum, Avg)

```python
async def total_size_for_user(self, user_id: uuid.UUID) -> int:
    """Aggregate total message payload size bookmarked by user."""
    stmt = (
        select(func.sum(Message.size))
        .join(MessageBookmark, MessageBookmark.message_id == Message.id)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
        )
    )
    result = await self.session.execute(stmt)
    return result.scalar() or 0
```

### Joining Tables

```python
async def list_for_user_with_messages(
    self, user_id: uuid.UUID
) -> Sequence[tuple[MessageBookmark, Message]]:
    """Fetch bookmarks joined with message entities in a single round-trip."""
    stmt = (
        select(MessageBookmark, Message)
        .join(Message, MessageBookmark.message_id == Message.id)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
        )
        .order_by(MessageBookmark.created_at.desc())
    )
    result = await self.session.execute(stmt)
    return result.all()
```

---

## Advanced Query Building

### OR Conditions & Case-Insensitive Search

```python
from sqlalchemy import or_

async def search(self, user_id: uuid.UUID, query: str) -> Sequence[Message]:
    """Case-insensitive keyword search across content and author."""
    stmt = (
        select(Message)
        .where(
            Message.user_id == user_id,
            Message.tenant == self.tenant,
            or_(
                Message.content.ilike(f"%{query}%"),
                Message.author.ilike(f"%{query}%"),
            ),
        )
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

### IN Clauses

```python
async def list_by_ids(
    self, bookmark_ids: list[uuid.UUID]
) -> Sequence[MessageBookmark]:
    """Fetch all bookmarks matching an explicit list of IDs."""
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.id.in_(bookmark_ids),
            MessageBookmark.tenant == self.tenant,
        )
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

### Date Range Filtering

```python
from datetime import datetime

async def list_created_since(
    self, user_id: uuid.UUID, since: datetime
) -> Sequence[MessageBookmark]:
    """Fetch bookmarks created on or after a specific timestamp."""
    stmt = (
        select(MessageBookmark)
        .where(
            MessageBookmark.user_id == user_id,
            MessageBookmark.tenant == self.tenant,
            MessageBookmark.created_at >= since,
        )
        .order_by(MessageBookmark.created_at.desc())
    )
    result = await self.session.execute(stmt)
    return result.scalars().all()
```

---

## Method Design Principles

### Precise, Descriptive Naming
```python
# Clear intent
async def list_for_user(self, user_id: uuid.UUID) -> Sequence[MessageBookmark]: ...
async def get_for_user_and_message(self, user_id: uuid.UUID, message_id: uuid.UUID) -> MessageBookmark | None: ...
async def count_for_user(self, user_id: uuid.UUID) -> int: ...

# Vague / Ambiguous
async def get_bookmarks(self, user_id: uuid.UUID): ...
async def find(self, user_id: uuid.UUID, message_id: uuid.UUID): ...
```

### Explicit Return Type Signatures
* **Single item:** `Model | None` via `.scalar_one_or_none()` or `session.get()`
* **Collections:** `Sequence[Model]` via `result.scalars().all()`
* **Aggregations:** `int`, `float`, or `Decimal` via `result.scalar()`

### Mandatory Tenant Scoping
Every non-system query must include a tenant predicate to guarantee isolation:

```python
.where(
    MessageBookmark.user_id == user_id,
    MessageBookmark.tenant == self.tenant,
)
```

---

## Performance & Optimization

### Preventing N+1 Queries
Avoid lazy relationship access inside iteration loops:

```python
# Bad: Triggers an additional SELECT for every item in iteration
bookmarks = await repo.list_for_user(user_id)
for bookmark in bookmarks:
    message = bookmark.message  # N+1 query execution

# Good: Joins or eager loads in a single database round-trip
stmt = (
    select(MessageBookmark, Message)
    .join(Message, MessageBookmark.message_id == Message.id)
    .where(
        MessageBookmark.user_id == user_id,
        MessageBookmark.tenant == self.tenant,
    )
)
```

### Indexing Critical Predicates
Ensure database indexes cover frequent filter targets:
* Composite index: `(tenant, user_id)`
* Foreign keys: `(message_id)`
* Sort columns: `(created_at DESC)`

---

## Testing Repositories

**File:** `tests/integration/domains/messaging/test_repository.py`

```python
import pytest
from app.domains.messaging.repository import BookmarkRepository

@pytest.mark.asyncio
async def test_list_for_user_returns_newest_first(db_session, user_factory, message_factory, bookmark_factory):
    """Bookmarks are returned strictly ordered by created_at DESC."""
    user = await user_factory.create()
    msg1 = await message_factory.create()
    msg2 = await message_factory.create()
    
    bm1 = await bookmark_factory.create(user_id=user.id, message_id=msg1.id)
    bm2 = await bookmark_factory.create(user_id=user.id, message_id=msg2.id)
    await db_session.commit()
    
    repo = BookmarkRepository(db_session, user.tenant)
    results = await repo.list_for_user(user.id)
    
    assert len(results) == 2
    assert results[0].id == bm2.id
    assert results[1].id == bm1.id

@pytest.mark.asyncio
async def test_list_for_user_filters_by_tenant(db_session, user_factory, message_factory, bookmark_factory):
    """Tenants cannot access records owned by another tenant."""
    user1 = await user_factory.create(tenant="tenant-1")
    user2 = await user_factory.create(tenant="tenant-2")
    msg = await message_factory.create()
    
    bm1 = await bookmark_factory.create(user_id=user1.id, message_id=msg.id, tenant="tenant-1")
    bm2 = await bookmark_factory.create(user_id=user2.id, message_id=msg.id, tenant="tenant-2")
    await db_session.commit()
    
    repo1 = BookmarkRepository(db_session, "tenant-1")
    results1 = await repo1.list_for_user(user1.id)
    
    assert len(results1) == 1
    assert results1[0].id == bm1.id
```

---

## Anti-Patterns & Common Pitfalls

### 1. Missing Tenant Filters
```python
# Bad: Leaks data across tenant boundaries
stmt = select(MessageBookmark).where(MessageBookmark.user_id == user_id)

# Good: Explicitly scoped
stmt = select(MessageBookmark).where(
    MessageBookmark.user_id == user_id,
    MessageBookmark.tenant == self.tenant,
)
```

### 2. Pagination Without Sorting
```python
# Bad: Database row order is indeterminate without explicit sort
stmt = select(MessageBookmark).limit(10).offset(20)

# Good: Deterministic windowing
stmt = (
    select(MessageBookmark)
    .order_by(MessageBookmark.created_at.desc())
    .limit(10)
    .offset(20)
)
```

### 3. Calling `.commit()` in Repository Methods
Repositories should only call `.flush()` to push changes to the active session. Commit lifecycle management belongs entirely to the `UnitOfWork` context manager in the service layer.