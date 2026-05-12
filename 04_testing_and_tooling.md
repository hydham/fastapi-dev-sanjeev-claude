# Chapter 4: Testing and Tooling

## Why Tests Matter (And Why They're Often Skipped)

Here's the honest truth about testing: most developers skip it when they're starting out, not because they're lazy, but because nobody really explains *why* tests matter in a concrete way. The abstract answer — "tests catch bugs" — isn't motivating enough when you're trying to ship something.

So here's the concrete version. Imagine you wrote the `create_user` function two months ago. Today, a teammate refactors the database layer and accidentally breaks how sessions are committed. Without tests, you find out about this when a real user tries to sign up and gets an error. With tests, you find out in two seconds when the test suite runs and the `test_create_user` test turns red. That's it. That's the whole value proposition. Tests are a fast, automated way to know when something you built stopped working.

This project has a simple, practical test setup — and it's a great template to build on.

---

## The Test Folder Structure

Remember from Chapter 1 that the `tests/` folder mirrors the `app/` folder structure. Here's what it looks like:

```
tests/
├── conftest.py           ← shared test setup (the test database lives here)
└── api/
    └── v1/
        └── test_users.py ← tests for the users routes
```

The `conftest.py` file is special — it's automatically loaded by pytest before your tests run. It's where you put fixtures (reusable setup functions) that multiple test files need. In this project, the most important fixture is the test database.

---

## Setting Up the Test Database: `conftest.py`

The whole trick to isolated, fast tests is this: instead of using your real database (which might have real data and might be running on a remote server), you use an in-memory SQLite database that's created fresh for every test run and thrown away afterwards.

```python
# tests/conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.database.db import Base

# An in-memory SQLite database.
# "sqlite:///:memory:" means "create a database that only exists in RAM"
# It's created when the test suite starts and vanishes when it ends.
SQLALCHEMY_TEST_DATABASE_URL = "sqlite:///:memory:"

# Create a new engine pointing to the in-memory database
test_engine = create_engine(
    SQLALCHEMY_TEST_DATABASE_URL,
    # This connect_args is SQLite-specific.
    # It allows the same connection to be used across multiple threads,
    # which is needed because FastAPI runs tests with multiple threads.
    connect_args={"check_same_thread": False}
)

# A session factory for the test database
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=test_engine)

@pytest.fixture(scope="function")
def test_db():
    """
    This fixture:
    1. Creates all the database tables fresh before each test
    2. Provides a session to the test
    3. Drops all tables after the test finishes (cleanup)
    scope="function" means this runs fresh for EVERY individual test function.
    This guarantees tests don't interfere with each other.
    """
    Base.metadata.create_all(bind=test_engine)   # Set up tables
    db = TestingSessionLocal()
    try:
        yield db    # Give the test a clean database session
    finally:
        db.close()
        Base.metadata.drop_all(bind=test_engine)  # Tear down tables
```

The `scope="function"` part is important. It means every single test function gets a brand new, empty database. Test A creating a user doesn't affect Test B — they each run in their own isolated world. If you used `scope="session"` instead, all tests would share one database, and the order you run them in would matter. That leads to flaky, hard-to-debug tests.

---

## Writing the Tests: `tests/api/v1/test_users.py`

Now let's look at the actual tests:

```python
# tests/api/v1/test_users.py
import pytest
from fastapi.testclient import TestClient
from app.main import app
from app.api.v1.users import get_user_service
from app.services.user_service import UserService
from tests.conftest import TestingSessionLocal

def override_get_user_service():
    """
    This is the test double for get_user_service.
    When FastAPI asks for a UserService during tests,
    it gets this function instead — which uses the test database.
    """
    db = TestingSessionLocal()
    try:
        yield UserService(db)
    finally:
        db.close()

# Override the dependency — replace the real one with the test one
app.dependency_overrides[get_user_service] = override_get_user_service

# TestClient wraps the FastAPI app and lets you make HTTP requests in tests
# without actually starting a real server
client = TestClient(app)


def test_create_user():
    """Test the happy path: creating a user should return 200 with the user's data."""
    response = client.post("/api/v1/users", json={"name": "Alice"})

    # Check the HTTP status code
    assert response.status_code == 200

    # Parse the response body and check the data
    data = response.json()
    assert data["name"] == "Alice"

    # The database should have assigned an ID
    assert "id" in data


def test_get_users():
    """Test that after creating a user, we can fetch them back."""
    # First, create a user
    client.post("/api/v1/users", json={"name": "Bob"})

    # Then fetch all users
    response = client.get("/api/v1/users")

    assert response.status_code == 200
    users = response.json()

    # There should be at least one user
    assert len(users) >= 1

    # The user we created should be in the list
    names = [u["name"] for u in users]
    assert "Bob" in names


def test_get_user_not_found():
    """Test the sad path: requesting a user that doesn't exist should return 404."""
    response = client.get("/api/v1/users/99999")
    assert response.status_code == 404
```

A few things to notice here. First, the tests read like plain English. `test_create_user` creates a user and checks that the response has the right data. `test_get_user_not_found` checks that missing users return a 404. You don't need to know the internals of FastAPI or SQLAlchemy to understand what these tests are checking.

Second, you can see the "happy path first, then edge cases" philosophy in action. Start with the case that's supposed to work. Once that's green, add the cases that are supposed to fail gracefully.

Third, notice there's no external database being called. No real server is running. The whole test suite runs entirely in memory, which means it's fast and reproducible anywhere — your laptop, a CI server, a teammate's machine.

---

## What Tests to Add Next

The three tests above are a starting point, not a complete test suite. Here's a mental checklist for expanding coverage over time, roughly in priority order.

Start with all the happy paths — create, read, update, delete all working correctly. Then add validation tests: what happens if you send an empty name? What if you omit required fields entirely? Then add not-found cases for every endpoint that looks up a resource by ID. After that, you can start testing business rules — if you add a rule like "usernames must be unique," write a test that creates two users with the same name and checks the right error comes back.

One thing to specifically avoid: don't make real network calls in unit tests. If your service calls an external API (like a payment processor or an email service), mock that out. Tests that depend on external services are slow, flaky, and break when the internet is down. Those external integrations deserve their own separate integration test suite that you run less frequently.

---

## Tooling: UV for Dependency Management

UV is the dependency manager used in this project, and it's worth spending a moment on because it's relatively new but has quickly become the fastest and cleanest option for Python projects.

The two files UV uses are `pyproject.toml` (which you edit manually to declare what you need) and `uv.lock` (which UV generates automatically and you commit to git).

Adding a new dependency works like this:

```bash
uv add fastapi           # Add fastapi as a runtime dependency
uv add pytest --dev      # Add pytest as a dev-only dependency (not needed in production)
```

Installing everything on a fresh machine (or in CI) is just:

```bash
uv sync                  # Reads uv.lock and installs exactly those versions
```

The lock file is the key piece. It records the exact version of every dependency — including the dependencies of your dependencies — so that `uv sync` produces the exact same environment every time, on every machine. No more "it works on my machine" problems caused by slightly different library versions.

Here's what the relevant section of `pyproject.toml` looks like:

```toml
[project]
name = "my-app"
version = "0.1.0"
requires-python = ">=3.13"

dependencies = [
    "fastapi>=0.111.0",
    "sqlalchemy>=2.0.0",
    "pydantic-settings>=2.0.0",
    "uvicorn>=0.29.0",
]

[tool.pytest.ini_options]
# This tells pytest that the root of your Python code is the current directory.
# Without this, test imports like "from app.models.user import UserRead" would fail
# because Python wouldn't know where "app" starts.
pythonpath = ["."]
```

That `pythonpath = ["."]` line in the pytest config is easy to miss but critical. It ensures that imports in your test files use the exact same paths as imports in your application code. If `main.py` does `from app.models.user import UserRead`, your test file can do the same thing without any path hacks.

---

## Tooling: Docker and Docker Compose

Docker solves a problem you'll feel acutely once you try to onboard a second developer or deploy to the cloud: "it works on my machine." Docker packages your application and its entire runtime environment — the right Python version, the right system libraries, the exact dependencies — into a container image that runs identically everywhere.

The `Dockerfile` defines how that image is built:

```dockerfile
# Start from an official Python 3.13 image as the base
FROM python:3.13-slim-bookworm

# Install build tools (needed for some Python packages that have C extensions)
RUN apt-get update && apt-get install -y build-essential

# Install UV — we'll use it to manage dependencies inside the container too
RUN pip install uv

# Set the working directory inside the container
WORKDIR /app

# Copy dependency files first (before the rest of the code).
# Docker caches layers — if these files haven't changed, it skips re-installing deps.
# This makes rebuilds much faster during development.
COPY pyproject.toml uv.lock ./

# Install dependencies using UV
RUN uv sync --frozen
# --frozen means "use exactly what's in uv.lock, don't update anything"

# Now copy the rest of the application code
COPY . .

# Tell Docker that the container listens on port 8000
EXPOSE 8000

# The command to run when the container starts
# uvicorn is the ASGI server that runs the FastAPI app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The order in the Dockerfile matters. Dependencies are copied and installed before the application code, which means Docker can cache the installation layer. If you change a Python file without changing `pyproject.toml`, Docker rebuilds only from the `COPY . .` line — skipping the slow dependency installation step. This makes your build loop much faster.

The `docker-compose.yml` is how you run the whole thing locally with one command:

```yaml
services:
  app:
    build: .              # Build the image from the Dockerfile in the current directory
    ports:
      - "8000:8000"       # Map port 8000 on your machine to port 8000 in the container
    environment:
      - DB_USER=admin
      - DB_PASSWORD=localpassword
      - DB_NAME=users_db
    volumes:
      - .:/app            # Mount your local code into the container
                          # This means changes to your code are reflected immediately
                          # without rebuilding the image
```

With this in place, starting the entire application is just:

```bash
docker compose up
```

And stopping it is:

```bash
docker compose down
```

The beautiful thing about this setup is that the environment you're running locally is essentially the same environment that will run in the cloud. Same Python version. Same dependencies. Same startup command. Surprises in production caused by environment differences become much rarer.

---

## Bringing It All Together

This is a small project, but it's built in a way that can grow without drama. The test setup can hold hundreds of tests without becoming slow or fragile. UV keeps dependencies consistent across every machine. Docker means local development matches production. And because the app is organized with clean boundaries — thin routes, business logic in services, config in one place — each of these pieces can be expanded or swapped independently.

The best projects aren't the ones with the most clever code. They're the ones where the next developer (or future you, three months from now) can sit down, run `docker compose up`, run `pytest`, see everything green, and immediately know where to add the next feature. That's what this structure is designed to give you.
