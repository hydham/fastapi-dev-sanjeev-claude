# Chapter 7: Schemas, Response Models, and the Users Table

## Why Schemas Matter So Much

Every serious API has an explicit contract with its clients. That contract says: "When you want to create a post, send me exactly this. When I give you a post back, expect exactly this." Pydantic schemas enforce that contract automatically.

Without schemas, clients could send:
- Missing required fields (no title for a post)
- Wrong types (a number where a string was expected)
- Extra fields you don't want (arbitrary data you didn't ask for)

And your responses could accidentally include:
- Sensitive data (password hashes, internal IDs)
- Database-internal fields users shouldn't see

Pydantic schemas give you control over both sides of every API interaction — what comes in and what goes out.

---

## Request Schemas vs Response Schemas — Why Both

Here's a pattern that trips up beginners: you need *different* schemas for creating vs returning data. Here's why.

When a client **creates a post**, they send:
```json
{
    "title": "My Post",
    "content": "Hello world",
    "published": true
}
```

When your API **returns a post**, the client expects:
```json
{
    "id": 42,
    "title": "My Post",
    "content": "Hello world",
    "published": true,
    "created_at": "2024-01-15T10:30:00Z",
    "owner_id": 7
}
```

The response includes `id`, `created_at`, and `owner_id` — fields that the client doesn't provide (the database generates `id` and `created_at`, and `owner_id` comes from authentication). If you used the same schema for both, you'd either:
- Require clients to provide `id` and `created_at` when creating (absurd)
- Or never include them in responses (useless)

Different schemas for different directions is the solution.

---

## The Full Schema Design Pattern

Here's the full schema structure for posts, using inheritance to avoid repetition:

```python
# app/schemas.py
from pydantic import BaseModel, EmailStr
from datetime import datetime
from typing import Optional

# ── POST SCHEMAS ──────────────────────────────────────────────────────────────

class PostBase(BaseModel):
    """Shared fields that appear in both request and response schemas"""
    title: str
    content: str
    published: bool = True

class PostCreate(PostBase):
    """Used when creating a post — client must provide title and content"""
    pass  # inherits everything from PostBase, nothing extra

class PostResponse(PostBase):
    """Used when returning a post — includes database-generated fields"""
    id: int
    created_at: datetime
    owner_id: int   # which user created this post
    
    class Config:
        orm_mode = True  # allows reading from SQLAlchemy ORM objects

# ── USER SCHEMAS ──────────────────────────────────────────────────────────────

class UserCreate(BaseModel):
    """Used when registering a new user"""
    email: EmailStr   # validates that this is a proper email format
    password: str

class UserResponse(BaseModel):
    """Used when returning a user — notice: NO password field!"""
    id: int
    email: EmailStr
    created_at: datetime
    
    class Config:
        orm_mode = True
```

The key design decisions:
- `PostBase` holds the shared fields so you don't repeat yourself
- `PostCreate` inherits them — clients don't need to know about `id`, `created_at`, `owner_id`
- `PostResponse` extends `PostBase` and adds the database-generated fields
- `UserResponse` deliberately excludes `password` — we never send password hashes to clients
- `EmailStr` from Pydantic validates that the email is properly formatted (requires `email-validator` package, which came with `pip install fastapi[all]`)

---

## Applying Response Models

Once schemas are defined, attach them to your routes:

```python
from typing import List

@app.get("/posts", response_model=List[PostResponse])
def get_posts(db: Session = Depends(get_db)):
    posts = db.query(models.Post).all()
    return posts   # FastAPI filters each post through PostResponse automatically

@app.get("/posts/{id}", response_model=PostResponse)
def get_post(id: int, db: Session = Depends(get_db)):
    post = db.query(models.Post).filter(models.Post.id == id).first()
    if not post:
        raise HTTPException(status_code=404, detail=f"Post with id {id} not found")
    return post

@app.post("/posts", status_code=201, response_model=PostResponse)
def create_post(post: schemas.PostCreate, db: Session = Depends(get_db)):
    new_post = models.Post(**post.dict())
    db.add(new_post)
    db.commit()
    db.refresh(new_post)
    return new_post
```

What `response_model` does: even if your database object has 20 fields, FastAPI will only include the fields defined in your response schema in the JSON response. Any field not in the schema gets silently dropped. This is the cleanest way to prevent accidental data leakage.

---

## Building the Users Table and Registration

Our social media app needs users. Users create posts, users vote — everything links back to a user account. Let's build the user functionality.

First, add the `User` model to `models.py`:

```python
from sqlalchemy import Column, Integer, String, Boolean
from sqlalchemy.sql.sqltypes import TIMESTAMP
from sqlalchemy.sql.expression import text
from .database import Base

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, nullable=False)
    email = Column(String, nullable=False, unique=True)
    # unique=True: no two users can register with the same email
    
    password = Column(String, nullable=False)
    # We'll store a HASH of the password, not the password itself
    
    created_at = Column(
        TIMESTAMP(timezone=True),
        nullable=False,
        server_default=text('now()')
    )
```

`unique=True` on the email column is critical. It tells PostgreSQL to reject any INSERT that would create a duplicate email. If someone tries to register twice with the same email, the database itself will throw an error.

---

## Creating the User Registration Route

Add this to your users router (`app/routers/user.py`):

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from .. import models, schemas
from ..database import get_db

router = APIRouter(
    prefix="/users",
    tags=["Users"]
)

@router.post("/", status_code=status.HTTP_201_CREATED, response_model=schemas.UserResponse)
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    # Hash the password before storing it (NEVER store plain text passwords)
    hashed_password = hash_password(user.password)  # we'll implement this next chapter
    user.password = hashed_password
    
    new_user = models.User(**user.dict())
    db.add(new_user)
    db.commit()
    db.refresh(new_user)
    
    return new_user   # returns UserResponse schema — excludes the password!
```

Because `response_model=schemas.UserResponse` and `UserResponse` doesn't include a `password` field, the hashed password never gets sent back to the client. Even though `new_user` has a password attribute, FastAPI filters it out. This is response models doing their job.

---

## Get User by ID

```python
@router.get("/{id}", response_model=schemas.UserResponse)
def get_user(id: int, db: Session = Depends(get_db)):
    user = db.query(models.User).filter(models.User.id == id).first()
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User with id {id} does not exist"
        )
    
    return user
```

This lets you look up any user's profile by their ID. The `UserResponse` schema means we return their email and ID — never their password hash.

---

## Removing Unnecessary Wrapper Keys

If you look at the current responses, they look like:

```json
{
    "data": [
        {"id": 1, "title": "..."}
    ]
}
```

The `"data"` key is unnecessary wrapping. Most APIs just return the data directly. Clean this up by removing the `{"data": ...}` wrapper:

```python
# Before:
return {"data": posts}

# After:
return posts
```

FastAPI is smart enough to serialize whatever you return — a list, a SQLAlchemy object, a dict, a Pydantic model. The `response_model` does the shape enforcement, so you don't need to wrap everything manually.

After this change, responses look like:

```json
[
    {"id": 1, "title": "My Post", "content": "..."},
    {"id": 2, "title": "Another Post", "content": "..."}
]
```

Or for a single post:

```json
{"id": 1, "title": "My Post", "content": "..."}
```

Much cleaner.

---

## Testing the User Endpoints

Create your first user in Postman:

**Request:**
- Method: POST
- URL: `{{URL}}/users`
- Body (raw JSON):
```json
{
    "email": "john@gmail.com",
    "password": "password123"
}
```

**Expected Response (201 Created):**
```json
{
    "id": 1,
    "email": "john@gmail.com",
    "created_at": "2024-01-15T10:30:00.123456Z"
}
```

Notice: no `password` field in the response. The schema filtered it out.

Try sending the same email again — you should get a 500 error from the database's unique constraint. We'll handle that error more gracefully in Chapter 8.

Try sending an invalid email like "notanemail":

```json
{
    "email": "notanemail",
    "password": "password123"
}
```

You'll get a 422 with the detail "value is not a valid email address" — Pydantic's `EmailStr` caught it before the request even reached your function.

---

## Auto-Generated Documentation with Schemas

Go to `http://127.0.0.1:8000/docs`. Now that you have proper schemas defined, the documentation is much more useful:

- Every route shows exactly what data it expects (the request schema)
- Every route shows exactly what data it returns (the response schema)
- You can expand any route, fill in the example data, and send real requests

The "Try it out" button in the docs sends actual requests to your running API. For testing during development, this is sometimes faster than switching to Postman.

Redoc (at `/redoc`) shows the same information in a different layout — some people prefer it for reading documentation.

Both are auto-generated entirely from your code. No maintenance required.
