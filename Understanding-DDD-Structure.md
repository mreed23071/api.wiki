# Understanding DDD Structure: Models, DTOs, Schemas

Why three distinct representations of the same concept exist in the codebase, and the rules for adding fields to each layer.

## Quick Navigation

* [The Three Layers](#the-three-layers)
* [Layer 1: Model (Database)](#layer-1-model-database)
* [Layer 2: DTO (Domain Data Transfer Object)](#layer-2-dto-domain-data-transfer-object)
* [Layer 3: Schema (HTTP Contract)](#layer-3-schema-http-contract)
* [Mapping Between Layers](#mapping-between-layers)
* [Why Three Layers?](#why-three-layers)
* [Real Example: Adding a Feature](#real-example-adding-a-feature)
* [When NOT to Add a Field](#when-not-to-add-a-field)
* [End-to-End Conversion Flow](#end-to-end-conversion-flow)
* [Quick Decision Tree](#quick-decision-tree)
* [Summary Comparison](#summary-comparison)

---

## The Three Layers

An entity transitions through three distinct representations as it travels from persistence to the client:

```mermaid
flowchart TD
    DB[(Database)] -->|SQLAlchemy Query| Model[Layer 1: ORM Model<br/>Database schema & session state]
    Model -->|Domain Conversion| DTO[Layer 2: Domain DTO<br/>Clean dataclass & business logic]
    DTO -->|Route Conversion| Schema[Layer 3: Pydantic Schema<br/>HTTP serialization & client contract]
    Schema --> Client[HTTP Response JSON]
```

Each layer isolates a single responsibility to maintain clean architectural boundaries.

---

## Layer 1: Model (Database)

**File:** `src/app/domains/messaging/models.py`

The Model directly reflects the database schema. It contains column types, table constraints, relationships, and SQLAlchemy tracking metadata.

```python
from datetime import UTC, datetime
import uuid
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.core.database import Base

class MessageBookmark(Base):
    """The bookmark entity as persisted in the database."""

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

### Characteristics
* Mirrors database tables, column types, and foreign key constraints exactly.
* Contains ORM state tracking (knows if an entity is dirty, attached, or deleted).
* Can trigger lazy loading on accessed relationships.

### When to add a field
* Add a field **only** when data must be physically stored, indexed, or constrained in PostgreSQL.

---

## Layer 2: DTO (Domain Data Transfer Object)

**File:** `src/app/domains/messaging/dto.py`

The DTO is a decoupled, immutable snapshot of domain data. Services and business logic consume and produce DTOs without holding active database session references.

```python
from dataclasses import dataclass
from datetime import UTC, datetime, timedelta
import uuid
from app.domains.messaging.models import MessageBookmark

@dataclass(frozen=True)
class BookmarkView:
    """A bookmark representation consumed by domain logic."""

    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime

    @classmethod
    def from_entity(cls, bookmark: MessageBookmark) -> "BookmarkView":
        """Convert an ORM entity into a clean DTO."""
        return cls(
            id=bookmark.id,
            user_id=bookmark.user_id,
            message_id=bookmark.message_id,
            created_at=bookmark.created_at,
        )

    @property
    def is_recent(self) -> bool:
        """Domain calculation: true if created within the last 7 days."""
        return self.created_at > datetime.now(UTC) - timedelta(days=7)
```

### Characteristics
* Pure Python dataclass with zero database or framework metadata.
* Detached from the database session—safe to pass across boundaries, cache, or run calculations against without side effects.
* Contains domain-level properties and business helper methods.

### When to add a field
* Add a field when domain logic or downstream services require access to a raw attribute or a derived business calculation.

---

## Layer 3: Schema (HTTP Contract)

**File:** `src/app/api/v1/schemas/messaging.py`

The Schema defines the public API contract. Built using Pydantic, it enforces request validation, documentation constraints, and JSON serialization.

```python
from datetime import datetime
import uuid
from pydantic import BaseModel, ConfigDict, Field
from app.domains.messaging.dto import BookmarkView

class BookmarkRead(BaseModel):
    """The public API response contract for a bookmark."""

    model_config = ConfigDict(from_attributes=True)

    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime
    message_content: str | None = Field(default=None, description="Preview of bookmarked content.")

    @classmethod
    def from_view(cls, view: BookmarkView, message_content: str | None = None) -> "BookmarkRead":
        """Convert a domain DTO into the external HTTP contract."""
        return cls(
            id=view.id,
            user_id=view.user_id,
            message_id=view.message_id,
            created_at=view.created_at,
            message_content=message_content,
        )
```

### Characteristics
* Enforces HTTP validation rules, serialization, and OpenAPI schema generation.
* Can structure data differently than the internal database (e.g., nesting fields, hiding internal columns, formatting dates).

### When to add a field
* Add a field when external API clients need to consume or submit that data over HTTP.

---

## Mapping Between Layers

Each boundary crossing requires an explicit transformation method:

* **Model -> DTO:** `BookmarkView.from_entity(model)`
* **DTO -> Schema:** `BookmarkRead.from_view(dto)`
* **Schema -> Domain:** Request input models are parsed into domain commands or mapped explicitly in the route/service.

```python
# Anti-Pattern: Returning ORM models directly from HTTP routes
@router.get("/{id}")
async def get_bookmark(id: uuid.UUID, service: MessageServiceDep):
    bookmark = await service.get_bookmark(id)
    return bookmark  # Leaks database metadata and can cause lazy-loading crashes during serialization

# Best Practice: Explicit transformation through DTO to Schema
@router.get("/{id}", response_model=BookmarkRead)
async def get_bookmark(id: uuid.UUID, service: MessageServiceDep) -> BookmarkRead:
    view = await service.get_bookmark(id)   # Returns BookmarkView DTO
    return BookmarkRead.from_view(view)     # Serializes via BookmarkRead Schema
```

---

## Why Three Layers?

### Without Layer Separation (Monolithic Model)
* Database column renames immediately break external client contracts.
* Internal database metadata (e.g., `tenant_id`, salt hashes, audit columns) risk accidental public exposure.
* Testing business logic requires active database engines and ORM session fixtures.

### With Layer Separation (Decoupled DDD)
* **Model:** Database schema migrations happen freely without altering public contracts.
* **DTO:** Core business calculations execute in pure Python unit tests without mocking database sessions.
* **Schema:** External API endpoints can version, rename, or reshape responses without touching database tables.

---

## Real Example: Adding a Feature

**Scenario:** Add an `is_favorite` flag to bookmarks.

### 1. Database Model Layer
Add the persisted column with default configuration:

```python
# src/app/domains/messaging/models.py
class MessageBookmark(Base):
    __tablename__ = "message_bookmarks"
    
    # ... other columns
    is_favorite: Mapped[bool] = mapped_column(default=False, nullable=False)
```

### 2. Domain DTO Layer
Update the dataclass and add business calculations if necessary:

```python
# src/app/domains/messaging/dto.py
@dataclass(frozen=True)
class BookmarkView:
    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime
    is_favorite: bool  # Added to DTO

    @property
    def priority_level(self) -> str:
        return "high" if self.is_favorite else "standard"
```

### 3. API Schema Layer
Expose the field to the public contract:

```python
# src/app/api/v1/schemas/messaging.py
class BookmarkRead(BaseModel):
    id: uuid.UUID
    user_id: uuid.UUID
    message_id: uuid.UUID
    created_at: datetime
    is_favorite: bool  # Exposed to API clients
```

---

## When NOT to Add a Field

* **Do not add to Model** if the data is transient, purely UI-driven, or computed on the fly. Keep the database schema lean.
* **Do not add to DTO** if the attribute is purely an internal ORM concern (such as `_sa_instance_state` or raw row version counters).
* **Do not add to Schema** if the field exposes multi-tenant identifiers, internal foreign keys, or sensitive backend state not needed by the caller.

---

## End-to-End Conversion Flow

```python
# 1. Service Layer: Interacts with the database and returns a pure DTO
async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView:
    message = await self.uow.messages.get(message_id)
    if message is None:
        raise NotFoundError("Message not found.", details={"message_id": str(message_id)})
    
    bookmark_entity = MessageBookmark(
        user_id=self.principal.user_id,
        message_id=message_id,
        tenant=self.principal.tenant,
    )
    
    async with self.uow.transaction():
        persisted = await self.uow.bookmarks.add(bookmark_entity)
    
    return BookmarkView.from_entity(persisted)

# 2. Route Layer: Receives input schema, invokes service, returns output schema
@router.post("", response_model=BookmarkRead, status_code=status.HTTP_201_CREATED)
async def create_bookmark(
    body: BookmarkCreate,
    service: MessageServiceDep,
) -> BookmarkRead:
    view = await service.create_bookmark(body.message_id)
    return BookmarkRead.from_view(view)
```

---

## Quick Decision Tree

```text
Should I add a field to:

├─ Model?
│   ├─ YES: Stored in PostgreSQL, part of migrations, or needs DB constraints.
│   └─ NO: Computed dynamically or only needed during request runtime.
│
├─ DTO?
│   ├─ YES: Used by business logic, domain services, or computed calculations.
│   └─ NO: Strictly an ORM internal implementation detail.
│
└─ Schema?
    ├─ YES: Publicly consumed or sent by HTTP API clients.
    └─ NO: Internal multi-tenant data, internal flags, or private backend state.
```

---

## Summary Comparison

| Layer | Primary Purpose | Key Concerns | Typical Examples |
| :--- | :--- | :--- | :--- |
| **Model** | Persistence | Database tables, column types, foreign keys, migrations | `created_at`, `user_id`, `tenant` |
| **DTO** | Domain Logic | Pure business rules, calculation properties, immutability | `is_recent`, `priority_level` |
| **Schema** | API Contract | Serialization, Pydantic validation, client docs, JSON format | `BookmarkRead`, `BookmarkCreate` |