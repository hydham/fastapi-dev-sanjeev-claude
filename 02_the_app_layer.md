# Chapter 2: The App Layer — Routes, Models, Database, and Services

## Let's Actually Look at the Code

Now that you understand *why* things are organized the way they are, let's crack open the `app/` folder and walk through what each piece actually looks like. By the end of this chapter, you'll see how a request that comes into your API travels through the entire app — from the route all the way down to the database and back up again.

We're building a simple users API. It can create a user, fetch all users, get a user by ID, update a user, and delete a user. Nothing fancy — but the patterns here scale to any level of complexity.

---

## The Entry Point: `main.py`

Every FastAPI app needs a starting point. Here's `main.py`:

```python
from fastapi import FastAPI
from app.api.v1 import users
from app.core.logging import setup_logging

# Set up the logger before anything else runs
setup_logging()

# Create the FastAPI app instance — this is the heart of everything
app = FastAPI()

# Register the users router so the app knows about those routes
app.include_router(users.router, prefix="/api/v1")
```

There's almost nothing here, and that's the point. `main.py` is not where you write logic — it's the wiring panel. It creates the app, pulls in the routes, and sets up cross-cutting concerns like logging. If you ever need to add a new section of your API (say, a `products` router), you'd add one more `include_router` line here. That's it.

The `prefix="/api/v1"` tells FastAPI that every route defined in `users.router` should be prefixed with `/api/v1`. So a route defined as `/users` inside the router becomes `/api/v1/users` in your running app.

---

## The API Layer: `app/api/v1/users.py`

This file defines the HTTP routes — the URLs your API responds to and what HTTP methods they accept (GET, POST, PUT, DELETE). Here's what it looks like:

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from app.database.db import get_db
from app.services.user_service import UserService
from app.models.user import UserCreate, UserRead

# APIRouter is like a mini FastAPI app — it holds a group of related routes
router = APIRouter()

@router.get("/users", response_model=list[UserRead])
def get_users(service: UserService = Depends(get_user_service)):
    # Just call the service and return — no business logic here
    return service.get_all_users()

@router.post("/users", response_model=UserRead)
def create_user(user: UserCreate, service: UserService = Depends(get_user_service)):
    return service.create_user(user)

@router.get("/users/{user_id}", response_model=UserRead)
def get_user(user_id: int, service: UserService = Depends(get_user_service)):
    return service.get_user_by_id(user_id)

@router.put("/users/{user_id}", response_model=UserRead)
def update_user(user_id: int, user: UserCreate, service: UserService = Depends(get_user_service)):
    return service.update_user(user_id, user)

@router.delete("/users/{user_id}")
def delete_user(user_id: int, service: UserService = Depends(get_user_service)):
    service.delete_user(user_id)
```

Notice how short each route function is. Every single one does the same three things: receive an HTTP request, call a method on the service, return the result. There's no database query in here. There's no `if/else` business logic. The route is just a translator — it speaks HTTP on one side and Python function calls on the other.

This thinness is intentional and valuable. When you need to change how users are fetched, you go to the service. When you need to change the URL structure, you come here. The two concerns never mix.

You'll also notice `Depends(get_user_service)` — that's dependency injection, which we'll cover in detail in Chapter 3. For now, just know it's FastAPI's way of creating and providing the `UserService` instance to each route function automatically.

---

## The Models: `app/models/user.py`

Models in this context means Pydantic schemas — they define the *shape* of data coming in and going out of your API. This is not the same as the database schema (that lives in `database/`).

```python
from pydantic import BaseModel

# This defines what data a client must send when creating a user.
# If they send something missing "name", FastAPI returns a 422 error automatically.
class UserCreate(BaseModel):
    name: str

# This defines what the API sends back when returning a user.
# It includes the database-generated "id" which wasn't in UserCreate.
class UserRead(BaseModel):
    id: int
    name: str

    class Config:
        # This tells Pydantic it's okay to read data from ORM objects
        # (like SQLAlchemy models), not just plain dictionaries
        from_attributes = True
```

The separation of `UserCreate` and `UserRead` is subtle but important. When you *create* a user, you don't have an ID yet — the database generates that. When you *read* a user back, you do have an ID and you want to return it. Using two different schemas makes that distinction explicit and prevents accidentally leaking internal fields (like a hashed password) in a response.

You can also add validation logic right here in the schema. If users need a valid email address, you'd add `email: EmailStr` and Pydantic handles the validation for you before the request even reaches your service.

---

## The Database: `app/database/db.py`

This file sets up two things: the SQLAlchemy engine (the connection to your database) and the table schema (what the `users` table looks like).

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from app.core.config import settings

# The engine is the actual connection to your database.
# settings.database_url is something like "sqlite:///./app.db" or a full Postgres URL.
engine = create_engine(settings.database_url)

# A SessionLocal is a factory for creating database sessions.
# Each request to your API gets its own session — like its own conversation with the DB.
# autocommit=False means you have to manually commit changes (safer, gives you control).
# autoflush=False means SQLAlchemy won't automatically push changes to the DB mid-session.
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base is the parent class for all your database table definitions.
# Any class that inherits from Base and has __tablename__ becomes a real database table.
Base = declarative_base()

# This is the actual database table definition.
# SQLAlchemy reads this class and knows how to create and query the "users" table.
class User(Base):
    __tablename__ = "users"

    # Integer primary key — the database auto-increments this for every new row
    id = Column(Integer, primary_key=True, index=True)

    # A string column for the user's name. index=True makes lookups by name faster.
    name = Column(String, index=True)

# This function is used by FastAPI's dependency injection (more in Chapter 3).
# It creates a session, yields it to the route, and then closes it when done.
def get_db():
    db = SessionLocal()
    try:
        yield db       # "here's your session, use it"
    finally:
        db.close()     # "I'm done, clean up regardless of what happened"
```

The `yield` in `get_db` is worth understanding because it looks a bit odd at first. This is a Python generator used as a context manager. When FastAPI calls `get_db`, it runs up to the `yield`, gives the session to whoever needs it, and then — after the request is fully handled — comes back and runs `finally: db.close()`. This guarantees the connection is always cleaned up, even if an exception happens during the request.

On the question of file organization: for a small project, keeping the engine setup and the table schema in one file is fine. As your project grows and you add more tables, you might want to split them — the engine/session in a `session.py` and the schemas in a `models.py` or separate files per table. Don't over-engineer it early; refactor when the file actually gets unwieldy.

---

## The Service Layer: `app/services/user_service.py`

This is the most important folder in the whole project. The service is where your business logic lives — not in the routes, not in the database file, right here.

```python
from sqlalchemy.orm import Session
from app.database.db import User
from app.models.user import UserCreate

class UserService:
    # The service receives a database session when it's created.
    # It stores it on self so all methods can use the same session.
    def __init__(self, db: Session):
        self.db = db

    def get_all_users(self):
        # Query the users table and return all rows as a list
        return self.db.query(User).all()

    def get_user_by_id(self, user_id: int):
        # Look up a user by their primary key
        return self.db.query(User).filter(User.id == user_id).first()

    def create_user(self, user_data: UserCreate):
        # Create a new User object from the incoming data
        new_user = User(name=user_data.name)

        # Stage it for saving (doesn't hit the DB yet)
        self.db.add(new_user)

        # Actually write it to the database
        self.db.commit()

        # Refresh the object so it picks up the auto-generated ID from the DB
        self.db.refresh(new_user)

        return new_user

    def update_user(self, user_id: int, user_data: UserCreate):
        user = self.get_user_by_id(user_id)
        if user:
            user.name = user_data.name
            self.db.commit()
            self.db.refresh(user)
        return user

    def delete_user(self, user_id: int):
        user = self.get_user_by_id(user_id)
        if user:
            self.db.delete(user)
            self.db.commit()
```

Notice how this class has zero knowledge of HTTP. There are no `Request` or `Response` objects here. No HTTP status codes. The service just speaks Python — it takes data in, does something with the database, and returns data out. This is a big deal for two reasons.

First, it means you can write tests directly against the service without spinning up an HTTP server. You just create a `UserService` with a test database session and call its methods directly. Much simpler.

Second, it means swapping persistence is easy. If you decide next month to move from SQLite to PostgreSQL, or from a database to an external REST API, you make the changes inside this service. The routes don't change. The models don't change. Everything that depends on `UserService` keeps working.

You'll sometimes see this layer called a **repository** rather than a service, particularly if you're following the Repository pattern. The naming isn't critical — what matters is that this is the one place business logic lives.

---

## How a Request Flows Through the App

Let's trace a `POST /api/v1/users` request all the way through to make everything concrete:

1. A client sends a POST request with `{"name": "Alice"}` in the body.
2. FastAPI receives it and matches the URL + method to the `create_user` route in `users.py`.
3. FastAPI sees `user: UserCreate` in the function signature and automatically parses and validates the JSON body into a `UserCreate` object. If the body is malformed, it returns a 422 error before your code runs.
4. FastAPI also sees `Depends(get_user_service)` and calls `get_db()` to create a database session, then creates a `UserService` with that session.
5. Your `create_user` route function runs: it calls `service.create_user(user)`.
6. `UserService.create_user` creates a `User` object, adds it to the session, commits it to the database, and returns the saved user (now with an `id`).
7. The route returns that user object.
8. FastAPI sees `response_model=UserRead` and serializes the user into the `UserRead` shape (with `id` and `name`) as JSON.
9. The response — `{"id": 1, "name": "Alice"}` — goes back to the client.

The whole journey is clean, each layer does exactly one job, and you know exactly where to look if any step goes wrong.
