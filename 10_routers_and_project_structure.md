# Chapter 10: Routers, Project Structure, and Query Parameters

## Why Project Structure Matters

When you start a project, everything in `main.py` feels fine. But after a few weeks of adding routes, models, schemas, and utilities, a single file with 300+ lines becomes a nightmare to navigate.

Good project structure means:
- You can find any piece of code in seconds
- Different concerns live in separate files (routes, models, schemas, config)
- Adding a new feature doesn't require touching every file
- Other developers can understand the layout immediately

This chapter covers how the instructor structures the final project and why each decision was made.

---

## The Final Project Layout

```
fastapi/                          ← project root
├── app/                          ← all application code lives here
│   ├── __init__.py
│   ├── main.py                   ← app setup, router registration
│   ├── config.py                 ← environment variables / settings
│   ├── database.py               ← database connection and session
│   ├── models.py                 ← SQLAlchemy table definitions
│   ├── schemas.py                ← Pydantic request/response schemas
│   ├── oauth2.py                 ← JWT token creation and verification
│   ├── utils.py                  ← password hashing utilities
│   └── routers/                  ← one file per group of related routes
│       ├── __init__.py
│       ├── post.py               ← all /posts routes
│       ├── user.py               ← all /users routes
│       ├── auth.py               ← login route
│       └── vote.py               ← /vote route
│
├── .env                          ← environment variables (never commit!)
├── .gitignore                    ← what to exclude from git
└── venv/                         ← virtual environment (never commit!)
```

Each file has one clear responsibility. When something breaks with authentication, you go to `oauth2.py`. When a post route isn't working, you go to `routers/post.py`. When the database isn't connecting, you go to `database.py`.

---

## APIRouter — Splitting Routes Across Files

`APIRouter` is FastAPI's way of letting you define routes in separate files and then register them all in `main.py`.

In each router file, instead of `app.get(...)`, you use `router.get(...)`:

```python
# app/routers/post.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List, Optional
from .. import models, schemas, oauth2      # .. means "go up one folder to app/"
from ..database import get_db

router = APIRouter(
    prefix="/posts",   # every route in this file starts with /posts
    tags=["Posts"]     # groups routes under "Posts" in /docs
)

# Because prefix="/posts", these URLs become:
# "/" → GET /posts
# "/{id}" → GET /posts/{id}
# etc.

@router.get("/", response_model=List[schemas.PostVoteResponse])
def get_posts(
    db: Session = Depends(get_db),
    current_user = Depends(oauth2.get_current_user),
    limit: int = 10,
    skip: int = 0,
    search: Optional[str] = ""
):
    # ... query logic here

@router.post("/", status_code=status.HTTP_201_CREATED, response_model=schemas.PostResponse)
def create_post(post: schemas.PostCreate, db: Session = Depends(get_db),
                current_user = Depends(oauth2.get_current_user)):
    # ... create logic here

@router.get("/{id}", response_model=schemas.PostVoteResponse)
def get_post(id: int, db: Session = Depends(get_db),
             current_user = Depends(oauth2.get_current_user)):
    # ... get one post logic here

@router.delete("/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int, db: Session = Depends(get_db),
                current_user = Depends(oauth2.get_current_user)):
    # ... delete logic here

@router.put("/{id}", response_model=schemas.PostResponse)
def update_post(id: int, post: schemas.PostCreate, db: Session = Depends(get_db),
                current_user = Depends(oauth2.get_current_user)):
    # ... update logic here
```

The `prefix="/posts"` on the router means:
- `"/"` in the file → `/posts/` in the actual URL
- `"/{id}"` in the file → `/posts/{id}` in the actual URL

You never have to repeat `/posts` on every single decorator. If you ever rename the prefix, you change it in one place and all routes update automatically.

---

## Registering Routers in main.py

`main.py` becomes very clean — its only job is setting up the app and registering routers:

```python
# app/main.py
from fastapi import FastAPI
from . import models
from .database import engine
from .routers import post, user, auth, vote

# Create all tables (if they don't exist)
models.Base.metadata.create_all(bind=engine)

app = FastAPI()

# Register all routers — each one brings in its group of routes
app.include_router(post.router)
app.include_router(user.router)
app.include_router(auth.router)
app.include_router(vote.router)

# Optional: root endpoint for health check
@app.get("/")
def root():
    return {"message": "Hello World"}
```

`include_router` says "take all the routes defined in that router object and add them to this app." It's equivalent to having defined them all in `main.py`, just organized into separate files.

---

## Import Paths in the Routers

When files are inside packages (folders with `__init__.py`), you use **relative imports** to access sibling files:

```python
# Inside app/routers/post.py

from .. import models           # go up one level (to app/), import models
from .. import schemas          # go up one level (to app/), import schemas
from ..database import get_db   # go up one level, from database import get_db
from ..oauth2 import get_current_user  # go up one level, from oauth2 import...
```

- `.` means "current package" (the `routers/` folder)
- `..` means "parent package" (the `app/` folder)
- `...` would mean "grandparent package" (and so on)

If this is confusing, just remember: you need `..` to access any file in the `app/` folder from inside `app/routers/`.

---

## The tags Parameter — Organizing Documentation

The `tags` parameter on `APIRouter` groups your routes in the auto-generated documentation at `/docs`:

```python
router = APIRouter(
    prefix="/posts",
    tags=["Posts"]      # all routes go under "Posts" section in /docs
)
```

```python
router = APIRouter(
    prefix="/users",
    tags=["Users"]
)
```

```python
router = APIRouter(
    tags=["Authentication"]   # no prefix needed — just the login route
)
```

```python
router = APIRouter(
    prefix="/vote",
    tags=["Vote"]
)
```

In the docs page, you'll now see clean sections:
- **Posts** — all five post routes
- **Users** — create and get user routes
- **Authentication** — login route
- **Vote** — the vote route

This makes the documentation much easier to navigate, especially as the API grows.

---

## Query Parameters — Flexible Filtering

**Query parameters** are key-value pairs appended to URLs after a `?`. They let clients filter and customize results without needing new endpoints.

URL structure: `http://localhost:8000/posts?limit=5&skip=10&search=python`

In FastAPI, query parameters are defined just like regular function arguments — no special decorator needed. If a parameter isn't a path parameter (no `{curly_braces}` in the route), FastAPI treats it as a query parameter:

```python
@router.get("/")
def get_posts(
    db: Session = Depends(get_db),
    current_user = Depends(oauth2.get_current_user),
    limit: int = 10,           # GET /posts → uses default of 10
                               # GET /posts?limit=5 → uses 5
    skip: int = 0,             # GET /posts → uses default of 0
                               # GET /posts?skip=20 → skips first 20 (page 3 of 10-per-page)
    search: Optional[str] = "" # GET /posts → uses empty string (matches everything)
                               # GET /posts?search=python → filters to posts containing "python"
):
    results = db.query(models.Post, func.count(models.Vote.post_id).label("votes"))\
        .join(models.Vote, models.Vote.post_id == models.Post.id, isouter=True)\
        .group_by(models.Post.id)\
        .filter(models.Post.title.contains(search))\
        .limit(limit)\
        .offset(skip)\
        .all()
    
    return results
```

**How pagination works:**
- Page 1 (items 1-10): `?limit=10&skip=0`
- Page 2 (items 11-20): `?limit=10&skip=10`
- Page 3 (items 21-30): `?limit=10&skip=20`

The formula: `skip = (page_number - 1) * limit`

**URL encoding for spaces:** If your search term has spaces, use `%20` or `+` in the URL:
- `?search=top%20beaches` → searches for "top beaches"
- In Postman, just type the search term normally — Postman handles encoding automatically.

---

## Postman Environments for Clean Testing

As you build more routes and need to test both development and production, Postman's **environments** feature saves a lot of time.

**Create a Dev environment:**
1. Click Environments in Postman left panel
2. Click + to create new
3. Name: "Dev FastAPI"
4. Add variable: Key=`URL`, Value=`http://127.0.0.1:8000`
5. Save

**Use it in requests:**
Instead of `http://127.0.0.1:8000/posts`, type `{{URL}}/posts`. Postman replaces `{{URL}}` with the environment variable value.

When you deploy to production, create a "Production" environment with `URL=https://yourapp.com` and switch environments with one click.

**Automate token refresh:**
In your Login request's Tests tab:

```javascript
// After login, save the token to an environment variable
pm.environment.set("jwt", pm.response.json().access_token)
```

In all protected requests, go to Authorization tab → Bearer Token → `{{jwt}}`.

Now when you log in, every other request automatically gets the fresh token. No more manual copy-paste.

---

## The Complete main.py

Here's what the final clean `main.py` looks like:

```python
from fastapi import FastAPI
from . import models
from .database import engine
from .routers import post, user, auth, vote
from .config import settings

# Create all database tables that don't already exist
# SQLAlchemy reads all classes that inherit from Base (Post, User, Vote)
# and creates their corresponding tables
models.Base.metadata.create_all(bind=engine)

app = FastAPI()

# Register all route groups
app.include_router(post.router)
app.include_router(user.router)
app.include_router(auth.router)
app.include_router(vote.router)

@app.get("/")
def root():
    return {"message": "Welcome to my API"}
```

That's it. Short, readable, obvious. All the route logic lives in the router files where it belongs.

---

## The Complete Schemas File

Here's what the full `schemas.py` looks like by the end of Part 1:

```python
from pydantic import BaseModel, EmailStr, conint
from datetime import datetime
from typing import Optional

# ── USER SCHEMAS ──────────────────────────────────────────────────────────────

class UserCreate(BaseModel):
    email: EmailStr
    password: str

class UserResponse(BaseModel):
    id: int
    email: EmailStr
    created_at: datetime
    
    class Config:
        orm_mode = True

class UserLogin(BaseModel):
    email: EmailStr
    password: str

# ── POST SCHEMAS ──────────────────────────────────────────────────────────────

class PostBase(BaseModel):
    title: str
    content: str
    published: bool = True

class PostCreate(PostBase):
    pass

class PostResponse(PostBase):
    id: int
    created_at: datetime
    owner_id: int
    owner: UserResponse   # nested user — thanks to SQLAlchemy relationship()
    
    class Config:
        orm_mode = True

class PostVoteResponse(BaseModel):
    Post: PostResponse    # capital P — matches SQLAlchemy's query result structure
    votes: int
    
    class Config:
        orm_mode = True

# ── AUTH SCHEMAS ──────────────────────────────────────────────────────────────

class Token(BaseModel):
    access_token: str
    token_type: str

class TokenData(BaseModel):
    id: Optional[str] = None

# ── VOTE SCHEMA ───────────────────────────────────────────────────────────────

class Vote(BaseModel):
    post_id: int
    direction: conint(le=1)   # integer <= 1, so 0 or 1
```

---

## Summary: What We've Built

By the end of Part 1, the API has:

**Five post routes:**
- `GET /posts` — all posts with vote counts, filterable by search/limit/skip
- `GET /posts/{id}` — one post with vote count
- `POST /posts` — create a post (authenticated)
- `PUT /posts/{id}` — update a post (authenticated, only owner)
- `DELETE /posts/{id}` — delete a post (authenticated, only owner)

**Two user routes:**
- `POST /users` — register a new user
- `GET /users/{id}` — get a user's profile

**One auth route:**
- `POST /login` — log in, receive a JWT token

**One vote route:**
- `POST /vote` — add or remove a vote on a post (authenticated)

**The plumbing:**
- PostgreSQL database with `posts`, `users`, and `votes` tables
- SQLAlchemy ORM with models, relationships, and foreign keys
- Pydantic schemas for both input validation and output filtering
- JWT authentication protecting all write operations
- bcrypt password hashing so passwords are never stored in plain text
- Environment variables via Pydantic Settings so no secrets are hardcoded
- Clean project structure with separate files for each concern

Part 2 of the course covers testing (writing automated tests with pytest), database migrations with Alembic, deployment to Ubuntu servers and Heroku, Docker, and CI/CD with GitHub Actions. These notes will continue in the Part 2 files.
