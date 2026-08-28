# Error Handling & HTTP Status Codes

How domain errors flow from services to HTTP responses, and which error types to use across the architecture.

## Quick Navigation

* [Quick Reference](#quick-reference)
* [The Flow](#the-flow)
* [Error Types & Examples](#error-types--examples)
  * [NotFoundError (404)](#notfounderror-404)
  * [ConflictError (409)](#conflicterror-409)
  * [ValidationError (422)](#validationerror-422)
  * [PermissionError (403)](#permissionerror-403)
  * [AuthenticationError (401)](#authenticationerror-401)
* [Error Structure](#error-structure)
* [When to Raise, When to Let It Bubble](#when-to-raise-when-to-let-it-bubble)
* [Common Implementation Patterns](#common-implementation-patterns)
* [Testing Error Cases](#testing-error-cases)
* [HTTP Status Code Reference](#http-status-code-reference)
* [Anti-Patterns: What NOT to Do](#anti-patterns-what-not-to-do)
* [Error Response Format](#error-response-format)
* [Exception Handling Architecture](#exception-handling-architecture)

---

## Quick Reference

| Domain Error | HTTP Status | When to Use |
| :--- | :--- | :--- |
| `NotFoundError` | `404` | Requested resource does not exist |
| `ConflictError` | `409` | Operation violates state integrity (duplicate, invalid transition) |
| `ValidationError` | `422` | Request payload/parameters are malformed or fail domain rules |
| `PermissionError` | `403` | User is authenticated but lacks required authorization/scopes |
| `AuthenticationError`| `401` | Request lacks valid authentication credentials |
| *Unhandled Exception* | `500` | Uncaught application error (logged automatically) |

---

## The Flow

Data and errors flow outward in a single direction:

```mermaid
flowchart TD
    Svc["Service Layer<br/><code>raise NotFoundError('Message not found.')</code>"] --> Handler["FastAPI Global Exception Handler<br/>(Catches custom domain exceptions)"]
    Handler --> Map["Status & Schema Mapper<br/>(Maps domain error to 404 response structure)"]
    Map --> Client["Client HTTP Response<br/><code>404 Not Found</code><br/><code>{'detail': 'Message not found.'}</code>"]
```

Custom domain exception handlers are registered globally in the FastAPI app. Services raise domain exceptions without directly coupling to HTTP imports.

---

## Error Types & Examples

### NotFoundError (404)

**Use when:** The requested resource cannot be located.

```python
# In Service Layer
async def get_person(self, user_id: uuid.UUID) -> User:
    user = await self.uow.users.get(user_id)
    if user is None:
        raise NotFoundError(
            "User not found.",
            details={"user_id": str(user_id)}
        )
    return user
```

**Serialized HTTP Response:**
```json
{
  "detail": "User not found.",
  "status_code": 404,
  "details": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

* **Do not use** for input syntax errors (use `ValidationError`) or state collisions (use `ConflictError`).

---

### ConflictError (409)

**Use when:** The action cannot proceed because it conflicts with current database/domain state.

*Examples:*
* Creating a duplicate unique record (e.g., duplicate bookmark)
* Moving a parent node underneath its own child tree (circular reference)
* Deleting a parent resource with active cascading restrictions

```python
# In Service Layer
async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView:
    existing = await self.uow.bookmarks.get_for_user_and_message(
        self.principal.user_id, message_id
    )
    if existing is not None:
        raise ConflictError(
            "You've already bookmarked this message.",
            details={"message_id": str(message_id)}
        )
    # Proceed with creation...
```

**Serialized HTTP Response:**
```json
{
  "detail": "You've already bookmarked this message.",
  "status_code": 409,
  "details": {
    "message_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

---

### ValidationError (422)

**Use when:** Caller input fails explicit business or format validations not caught by Pydantic schemas.

```python
# In Service Layer
async def create_person(self, new: NewPerson) -> User:
    email = new.email.strip().lower()
    full_name = new.full_name.strip()
    
    if not email or not full_name:
        raise ValidationError(
            "A person requires a valid name and email address.",
            details={
                "email": email if email else "required",
                "full_name": full_name if full_name else "required"
            }
        )
    
    if "@" not in email:
        raise ValidationError(
            "Email address is invalid.",
            details={"email": email}
        )
    # Proceed with creation...
```

**Serialized HTTP Response:**
```json
{
  "detail": "A person requires a valid name and email address.",
  "status_code": 422,
  "details": {
    "email": "required",
    "full_name": "required"
  }
}
```

---

### PermissionError (403)

**Use when:** The client is authenticated, but lacks sufficient permissions or tenant scope for the requested resource.

```python
# In Service Layer
async def delete_account(self, account_id: uuid.UUID) -> AccountDeletionResult:
    account = await self._require_account(account_id)
    
    if account.user_id != self.principal.user_id and "admin" not in self.principal.scopes:
        raise PermissionError(
            "You do not have permission to delete this account.",
            details={"account_id": str(account_id)}
        )
    # Proceed with deletion...
```

**Serialized HTTP Response:**
```json
{
  "detail": "You do not have permission to delete this account.",
  "status_code": 403,
  "details": {
    "account_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

---

### AuthenticationError (401)

**Use when:** The request lacks authentication or the token signature/session has expired.

```python
# In Auth middleware or manual security assertions
if not self.principal.is_authenticated:
    raise AuthenticationError("Authentication required.")
```

**Serialized HTTP Response:**
```json
{
  "detail": "Authentication required.",
  "status_code": 401
}
```

---

## Error Structure

All custom domain exceptions inherit from a base `AppError` class:

```python
from app.core.errors import NotFoundError, ConflictError, ValidationError

# Basic message
raise NotFoundError("User not found.")

# Message with structured debug metadata
raise NotFoundError(
    "User not found.",
    details={"user_id": "550e8400-e29b-41d4-a716-446655440000"}
)
```

---

## When to Raise, When to Let It Bubble

### Raise Explicitly in Services
```python
# Good: Service validates domain invariants and raises explicitly
async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView:
    message = await self.uow.messages.get(message_id)
    if message is None:
        raise NotFoundError("Message not found.", details={"message_id": str(message_id)})
    # ...
```

### Never Suppress Errors Silently
```python
# Bad: Masking domain failure behind a None return or broad except block
async def create_bookmark(self, message_id: uuid.UUID) -> BookmarkView | None:
    try:
        message = await self.uow.messages.get(message_id)
        if message is None:
            return None  # Masks missing resource state
    except Exception:
        return None      # Swallows database/system errors
```

### Keep Routes Thin
```python
# Good: Route delegates cleanly and allows exceptions to bubble to the global handler
@router.post("", response_model=BookmarkRead, status_code=status.HTTP_201_CREATED)
async def create_bookmark(
    body: BookmarkCreate,
    service: MessageServiceDep,
) -> BookmarkRead:
    view = await service.create_bookmark(body.message_id)
    return BookmarkRead.from_view(view)
```

---

## Common Implementation Patterns

### 1. Check Existence Before Operating
```python
async def delete_bookmark(self, bookmark_id: uuid.UUID) -> None:
    bookmark = await self.uow.bookmarks.get(bookmark_id)
    if bookmark is None:
        raise NotFoundError("Bookmark not found.", details={"bookmark_id": str(bookmark_id)})
    
    async with self.uow.transaction():
        await self.uow.bookmarks.remove(bookmark)
```

### 2. Validate Authorization Rules
```python
async def delete_bookmark(self, bookmark_id: uuid.UUID) -> None:
    bookmark = await self.uow.bookmarks.get(bookmark_id)
    if bookmark is None:
        raise NotFoundError("Bookmark not found.", details={"bookmark_id": str(bookmark_id)})
    
    if bookmark.user_id != self.principal.user_id:
        raise PermissionError("You can only delete your own bookmarks.")
    
    async with self.uow.transaction():
        await self.uow.bookmarks.remove(bookmark)
```

### 3. Validate Before Insert
```python
async def create_person(self, new: NewPerson) -> User:
    email = new.email.strip().lower()
    if not email:
        raise ValidationError("Email is required.")
    
    existing = await self.uow.users.get_by_email(email)
    if existing is not None:
        raise ConflictError(
            "A person with that email already exists.",
            details={"email": email}
        )
    
    async with self.uow.transaction():
        user = await self.uow.users.add(User(email=email, full_name=new.full_name))
    return user
```

### 4. Cascade Summary Handlers
```python
async def forget_person(self, user_id: uuid.UUID) -> ForgetResult:
    user = await self._require_user(user_id)
    
    message_count = await self.uow.messages.count_for_user(user_id)
    accounts = await self.uow.relations.list_for_user(user_id)
    
    async with self.uow.transaction():
        await self.uow.users.remove(user)
    
    return ForgetResult(
        deleted_messages=message_count,
        deleted_accounts=len(accounts)
    )
```

---

## Testing Error Cases

```python
from unittest.mock import MagicMock
import pytest
from app.core.errors import NotFoundError, ConflictError

@pytest.mark.asyncio
async def test_create_bookmark_message_not_found(service, mock_uow):
    """Creating bookmark fails if message does not exist."""
    mock_uow.messages.get.return_value = None
    
    with pytest.raises(NotFoundError) as exc_info:
        await service.create_bookmark("nonexistent")
    
    assert "Message not found" in str(exc_info.value)

@pytest.mark.asyncio
async def test_create_bookmark_duplicate_raises_conflict(service, mock_uow):
    """Creating duplicate bookmark raises ConflictError."""
    mock_uow.messages.get.return_value = MagicMock()
    mock_uow.bookmarks.get_for_user_and_message.return_value = MagicMock()
    
    with pytest.raises(ConflictError) as exc_info:
        await service.create_bookmark("msg-123")
    
    assert "already bookmarked" in str(exc_info.value).lower()
```

---

## HTTP Status Code Reference

### 2xx: Success
* `200 OK` — Standard success payload returned.
* `201 Created` — New resource persisted.
* `204 No Content` — Operation succeeded; no response payload body (`DELETE` operations).

### 4xx: Client Errors
* `400 Bad Request` — Request syntax error or invalid query parameter structure.
* `401 Unauthorized` — Missing or invalid authentication token.
* `403 Forbidden` — Authenticated identity lacks required permissions.
* `404 Not Found` — Resource not found at specified identifier.
* `409 Conflict` — State collision or duplicate key.
* `422 Unprocessable Entity` — Schema or domain-level validation failure.

### 5xx: Server Errors
* `500 Internal Server Error` — Uncaught application failure.

---

## Anti-Patterns: What NOT to Do

### 1. Returning Errors in 200 Payloads
```python
# Bad: Embedding error state within a 200 OK response
@router.post("")
async def create_bookmark(body: BookmarkCreate, service: MessageServiceDep):
    try:
        view = await service.create_bookmark(body.message_id)
        return {"success": True, "data": BookmarkRead.from_view(view)}
    except NotFoundError:
        return {"success": False, "error": "Message not found"}  # Violates HTTP REST contracts
```

### 2. Status Code Misuse
```python
# Bad: Raising ValidationError when an entity is missing
if user is None:
    raise ValidationError("User not found")  # Should be NotFoundError (404)

# Bad: Raising ValidationError for duplicate records
if duplicate:
    raise ValidationError("Already exists")  # Should be ConflictError (409)
```

### 3. Leaking Sensitive Data in Details
```python
# Bad: Including raw sensitive input in exception details
raise ValidationError(f"Password '{password}' is too weak.")

# Good: Clear guidance without reflecting secrets
raise ValidationError("Password must be at least 12 characters and contain special characters.")
```

---

## Error Response Format

Standard JSON contract emitted by the global error handler:

```json
{
  "detail": "User not found.",
  "status_code": 404,
  "details": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

* `detail` *(string)*: Human-readable error description.
* `status_code` *(integer)*: Corresponding HTTP status code.
* `details` *(object, optional)*: Key-value context detailing the validation error or missing resource attributes.

---

## Exception Handling Architecture

The application handles error translation uniformly across the lifecycle:

```text
Domain Service (raises AppError subclass)
  ↳ FastAPI Router (allows exception to propagate)
    ↳ Custom App Exception Handler (intercepts AppError)
      ↳ JSONResponse(status_code=exc.status_code, content=exc.to_dict())
```

Services remain decoupled from the HTTP transport layer by relying entirely on domain exceptions.