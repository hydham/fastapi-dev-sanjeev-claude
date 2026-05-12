# Chapter 6: SQLAlchemy ORM — Working with the Database in Pure Python

## What Is an ORM and Why Use One?

An **ORM** (Object Relational Mapper) is a layer that sits between your Python application and your database. Instead of writing SQL strings, you define Python classes that represent your database tables, and you interact with the database using Python methods and objects. The ORM translates your Python code into SQL behind the scenes.

Here's what changes:

**Without ORM (raw SQL):**
```python
cursor.execute("SELECT * FROM posts WHERE id = %s", (str(id),))
post = cursor.fetchone()
```

**With ORM (SQLAlchemy):**
```python
post = db.query(models.Post).filter(models.Post.id == id).first()
```

Both do the exact same thing — query the database for a post by ID. The SQLAlchemy version reads like Python. You don't need to think about SQL syntax at all.

**Important to understand:** SQLAlchemy is completely independent from FastAPI. It's its own library that you can use in any Python project. FastAPI just happens to work very well with it.

**Also important:** SQLAlchemy still needs the psycopg2 driver to actually communicate with PostgreSQL. SQLAlchemy handles the Python-to-query translation, but psycopg2 handles the actual network communication with the database. Both need to be installed.

---

## Setting Up SQLAlchemy

Install it:

```bash
pip install sqlalchemy
```

Create a new file `app/database.py`. This file handles all the database connection setup:

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

# The connection string tells SQLAlchemy how to connect to our database
# Format: postgresql://<username>:<password>@<hostname>/<database_name>
SQLALCHEMY_DATABASE_URL = "postgresql://postgres:password123@localhost/fastapi"

# The engine is the actual connection to the database
# SQLAlchemy uses psycopg2 under the hood to talk to PostgreSQL
engine = create_engine(SQLALCHEMY_DATABASE_URL)

# SessionLocal is a factory for creating database sessions
# A session is like a temporary workspace for making queries
# autocommit=False: we manually commit changes (safer, gives us control)
# autoflush=False: changes aren't automatically pushed to the DB mid-session
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base is the parent class that all our table models will inherit from
# SQLAlchemy reads any class that inherits from Base and treats it as a database table
Base = declarative_base()
```

Two notes:
- `autocommit=False` means you have to manually commit changes (just like with psycopg2's `conn.commit()`). This is actually safer — if something goes wrong, uncommitted changes can be rolled back automatically.
- For SQLite (a simpler file-based database used in testing), you'd need an extra argument: `connect_args={"check_same_thread": False}`. For PostgreSQL, you don't need this.

---

## Defining Database Models

In SQLAlchemy, a "model" is a Python class that represents a database table. Each attribute of the class corresponds to a column.

Create `app/models.py`:

```python
from sqlalchemy import Column, Integer, String, Boolean
from sqlalchemy.sql.sqltypes import TIMESTAMP
from sqlalchemy.sql.expression import text
from .database import Base

class Post(Base):
    __tablename__ = "posts"   # the name of the table in PostgreSQL
    
    # Each Column() call defines one column in the table
    # The first argument is the data type
    
    id = Column(Integer, primary_key=True, nullable=False)
    # primary_key=True: this column is the primary key
    # nullable=False: this column cannot be empty
    # Note: we don't use SERIAL here — SQLAlchemy handles the auto-increment through primary_key=True
    
    title = Column(String, nullable=False)
    # String maps to VARCHAR in PostgreSQL
    
    content = Column(String, nullable=False)
    
    published = Column(Boolean, server_default='TRUE', nullable=False)
    # server_default='TRUE': PostgreSQL will default this to true if not provided
    # Note: use server_default (not default) for values the DATABASE provides
    
    created_at = Column(
        TIMESTAMP(timezone=True),
        nullable=False,
        server_default=text('now()')
        # text('now()') wraps the SQL function NOW() in a way SQLAlchemy understands
        # This tells PostgreSQL to automatically set the timestamp on insert
    )
```

The difference between `default` and `server_default`:
- `default` is handled by Python/SQLAlchemy before the query is sent
- `server_default` is handled by PostgreSQL itself when the row is inserted

For timestamps and database-managed defaults, always use `server_default`.

---

## Creating Tables Automatically

Here's one of the best features of SQLAlchemy: it can create your tables for you. Add this to `main.py`:

```python
from . import models
from .database import engine

# This reads all your model classes and creates the corresponding tables
# in PostgreSQL if they don't already exist
models.Base.metadata.create_all(bind=engine)
```

When your app starts, SQLAlchemy checks if the `posts` table exists in PostgreSQL. If it doesn't, it creates it. If it does, it leaves it alone.

**Important limitation:** SQLAlchemy only creates tables that don't exist yet. If you add a new column to your model, SQLAlchemy won't add that column to the existing table — it won't modify tables that already exist. To handle table modifications, you need a migration tool called Alembic (covered in a later chapter). For now, when you make changes to your models during development, just drop the table in pgAdmin and restart your app to recreate it.

---

## Database Sessions — The Connection to Every Request

When your app handles a request, it needs a temporary "workspace" to talk to the database. In SQLAlchemy, this is called a **session**. Sessions track the changes you're making and let you commit or roll them back.

Add this function to `database.py`:

```python
def get_db():
    """
    This function creates a database session for each request.
    The 'yield' makes this a generator — it gives the session to the caller,
    waits for them to finish, then runs the cleanup code in 'finally'.
    """
    db = SessionLocal()   # create a new session
    try:
        yield db          # give the session to the route function
    finally:
        db.close()        # always close the session when the request is done
```

The `yield` keyword is what makes this special. This is a **context manager generator**. Here's what happens:

1. A request comes in
2. `get_db()` is called: creates a session, hits `yield db`
3. FastAPI takes that `db` and passes it to your route function
4. Your route function runs (querying the database with `db`)
5. Your route function finishes
6. FastAPI comes back to `get_db()` and runs everything after `yield` — the `finally: db.close()` part
7. The session is closed, connection returned to the pool

The `try/finally` ensures the session is always closed, even if an error occurs during the request. No connection leaks.

---

## Dependency Injection — Getting the Session into Your Routes

How does each route function get access to the database session? Through **dependency injection** — FastAPI's system for automatically providing things that routes need.

In your route files:

```python
from fastapi import Depends
from sqlalchemy.orm import Session
from . import models
from .database import get_db

@app.get("/posts")
def get_posts(db: Session = Depends(get_db)):
    # db is a SQLAlchemy session, automatically created and injected by FastAPI
    # Depends(get_db) tells FastAPI: call get_db() and give me what it yields
    posts = db.query(models.Post).all()
    return {"data": posts}
```

`Depends(get_db)` is FastAPI's dependency injection syntax. It tells FastAPI: "before running this function, call `get_db()`, get the session it yields, and pass it here as `db`."

This pattern might look unusual at first, but it has a huge advantage: **testing**. When you write tests, you can replace `get_db` with a different function that returns a test database session. Your routes don't need to change at all — just swap the dependency.

---

## Rewriting CRUD with SQLAlchemy

Now let's rewrite all our CRUD operations using SQLAlchemy queries. The URLs, status codes, and schemas stay exactly the same. Only the database interaction changes.

### Get All Posts

```python
@app.get("/posts")
def get_posts(db: Session = Depends(get_db)):
    posts = db.query(models.Post).all()
    # db.query(models.Post) — "I want to query the Post table"
    # .all() — "give me every result"
    return {"data": posts}
```

To understand what SQL SQLAlchemy is generating, you can print the query before calling `.all()`:

```python
query = db.query(models.Post)
print(query)   # prints the SQL: SELECT posts.id, posts.title, ... FROM posts
posts = query.all()
```

### Get One Post

```python
@app.get("/posts/{id}")
def get_post(id: int, db: Session = Depends(get_db)):
    post = db.query(models.Post).filter(models.Post.id == id).first()
    # .filter() is like WHERE in SQL
    # models.Post.id == id creates the condition "WHERE posts.id = <id>"
    # .first() gets the first match and stops (more efficient than .all() for single items)
    
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} was not found"
        )
    
    return {"data": post}
```

Why `.first()` instead of `.all()`? Because ID is a primary key — there can only ever be one post with that ID. `.first()` finds the first match and immediately stops searching, which is more efficient. `.all()` would scan the rest of the table unnecessarily.

### Create a Post

```python
@app.post("/posts", status_code=status.HTTP_201_CREATED)
def create_post(post: schemas.PostCreate, db: Session = Depends(get_db)):
    # Option 1: Create the model instance manually
    # new_post = models.Post(title=post.title, content=post.content, published=post.published)
    
    # Option 2: Unpack the Pydantic schema dict (cleaner, scales to many fields)
    new_post = models.Post(**post.dict())
    # post.dict() converts Pydantic model to: {"title": "...", "content": "...", "published": True}
    # **post.dict() unpacks that dict as keyword arguments: title="...", content="...", published=True
    
    db.add(new_post)      # stage the new post (like writing but not saving yet)
    db.commit()           # commit to the database (actually saves it)
    db.refresh(new_post)  # refresh the object from the database to get the auto-generated id and created_at
    
    return {"data": new_post}
```

The three-step dance of `add`, `commit`, `refresh` is the SQLAlchemy way of inserting:

- `db.add(new_post)` — stages the new record (hasn't hit the database yet)
- `db.commit()` — writes it to the database permanently
- `db.refresh(new_post)` — re-fetches the row from the database so your Python object gets the auto-generated values (like `id` and `created_at`) that the database assigned

Without `db.refresh()`, your `new_post` object would still have `id = None` even after the commit, because Python doesn't know what the database assigned.

The `**post.dict()` shortcut is particularly nice. Instead of writing `title=post.title, content=post.content, published=post.published` (which gets tedious for schemas with many fields), you convert to a dict and unpack it. If you add a new field to your schema later, you don't need to touch this line at all.

### Delete a Post

```python
@app.delete("/posts/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int, db: Session = Depends(get_db)):
    # Save the query (not yet executed) so we can reuse it
    post_query = db.query(models.Post).filter(models.Post.id == id)
    post = post_query.first()   # execute the query to check if post exists
    
    if post is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    post_query.delete(synchronize_session=False)
    # We delete using the query object so SQLAlchemy knows exactly which rows to delete
    # synchronize_session=False is the recommended option for simple cases
    
    db.commit()
    # Return nothing — 204 means no content
```

Notice we save `db.query(models.Post).filter(models.Post.id == id)` in a variable called `post_query`. We then call `.first()` on it to check if the post exists, and if it does, we call `.delete()` on the same query object. This is a common pattern — store the query, reuse it.

### Update a Post

```python
@app.put("/posts/{id}")
def update_post(id: int, post: schemas.PostCreate, db: Session = Depends(get_db)):
    post_query = db.query(models.Post).filter(models.Post.id == id)
    existing_post = post_query.first()
    
    if existing_post is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    post_query.update(post.dict(), synchronize_session=False)
    # post.dict() gives us: {"title": "...", "content": "...", "published": True}
    # SQLAlchemy updates all those columns for the matching rows
    
    db.commit()
    
    updated_post = post_query.first()  # fetch the updated post to return it
    return {"data": updated_post}
```

`post_query.update()` takes a dictionary of field:value pairs and updates the matching rows. By passing `post.dict()`, we update all the fields in our schema at once.

---

## Schemas vs ORM Models — Understanding the Difference

This is a common source of confusion for beginners, so let's be very explicit.

**SQLAlchemy models** (`app/models.py`):
- Define what your **database tables** look like
- Used for database queries, creating rows, deleting rows
- Each class = one table, each attribute = one column
- Example: `models.Post` represents the `posts` table

**Pydantic schemas** (`app/schemas.py`):
- Define the **shape of API requests and responses**
- Used for validation (incoming requests) and serialization (outgoing responses)
- Have nothing to do with the database directly
- Example: `schemas.PostCreate` defines what data the client must send to create a post

They serve completely different purposes. Think of it this way:
- The ORM model is the **database blueprint** — what the table looks like
- The Pydantic schema is the **API contract** — what the client sends and receives

---

## The `orm_mode` Config

When you use a response model with SQLAlchemy, you'll hit an error. Pydantic, by default, only knows how to read data from Python dictionaries. SQLAlchemy returns objects (instances of your model classes), not dictionaries.

To tell Pydantic "it's okay to read from an ORM object," add this to your Pydantic response schemas:

```python
class PostResponse(BaseModel):
    id: int
    title: str
    content: str
    published: bool
    
    class Config:
        orm_mode = True   # allows Pydantic to read from SQLAlchemy objects
```

With `orm_mode = True`, Pydantic can read attributes using dot notation (`post.title`) instead of dictionary notation (`post['title']`). This is what makes SQLAlchemy objects compatible with FastAPI's response model system.

---

## Better Schema Organization with Inheritance

As you add more schemas, they can pile up. Using inheritance keeps things clean:

```python
from pydantic import BaseModel
from datetime import datetime

class PostBase(BaseModel):
    """Shared fields used by multiple schemas"""
    title: str
    content: str
    published: bool = True

class PostCreate(PostBase):
    """Schema for creating posts — inherits title, content, published from PostBase"""
    pass  # no extra fields needed beyond what PostBase has

class PostResponse(PostBase):
    """Schema for POST responses — adds the database-generated fields"""
    id: int
    created_at: datetime
    
    class Config:
        orm_mode = True
```

`PostCreate` inherits `title`, `content`, `published` from `PostBase`. If you add a field to `PostBase`, both `PostCreate` and `PostResponse` automatically get it. Less code to maintain.

For returning a list of posts:

```python
from typing import List

@app.get("/posts", response_model=List[PostResponse])
def get_posts(db: Session = Depends(get_db)):
    posts = db.query(models.Post).all()
    return posts  # FastAPI serializes each post using PostResponse
```

---

## Query Parameters — Filtering, Limiting, and Searching

**Query parameters** are key-value pairs appended to the URL after a `?`. You've seen them everywhere: `google.com/search?q=python+fastapi`. They let clients filter or customize what they get back without requiring a new endpoint.

In FastAPI, just add them as function parameters with default values:

```python
from typing import Optional

@app.get("/posts")
def get_posts(
    db: Session = Depends(get_db),
    limit: int = 10,           # max number of posts to return (default: 10)
    skip: int = 0,             # number of posts to skip (for pagination)
    search: Optional[str] = "" # search posts by title keyword
):
    posts = db.query(models.Post)\
        .filter(models.Post.title.contains(search))\
        .limit(limit)\
        .offset(skip)\
        .all()
    
    return {"data": posts}
```

Now clients can request:
- `GET /posts` — first 10 posts
- `GET /posts?limit=5` — first 5 posts
- `GET /posts?limit=5&skip=10` — posts 11-15 (page 3 of 5 per page)
- `GET /posts?search=beaches` — posts whose title contains "beaches"
- `GET /posts?search=beaches&limit=3` — first 3 posts containing "beaches"

To send multiple query parameters in Postman, use the `Params` tab and add them as key-value pairs. Postman will construct the URL for you.

`.contains(search)` generates SQL like `WHERE title LIKE '%beaches%'`. It's case-sensitive by default in PostgreSQL.

`.limit(limit)` generates `LIMIT 10`.

`.offset(skip)` generates `OFFSET 0`.

These chain together, and SQLAlchemy generates one efficient SQL query from all of them.
