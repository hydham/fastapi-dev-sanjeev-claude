# Chapter 3: Config, Logging, and Dependency Injection

## The Glue That Holds Everything Together

If Chapter 2 was about the bones of the application — the routes, models, database, and services — then this chapter is about the connective tissue. Config, logging, and dependency injection are the things that make the whole app feel like one coherent system rather than a bunch of disconnected files. They're also the things that, if done sloppily, cause the most pain when your project grows.

Let's go through each one.

---

## Config: `app/core/config.py`

One of the most common mistakes in early projects is scattering configuration everywhere. Someone hardcodes a database URL on line 47 of one file, an API key shows up as a string literal in another, and a feature flag is buried inside a conditional three functions deep. Six months later, when you need to change the database host for your staging environment, good luck finding everywhere you need to update.

The fix is simple: all configuration lives in one place, and that place is `config.py`.

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # General app settings
    app_name: str = "My App"       # Has a default — fine to put right here
    debug: bool = False             # Also has a default

    # Database settings — these should come from environment variables, not hardcoded
    db_user: str
    db_password: str
    db_name: str = "app_db"

    # A computed property that constructs the full database URL from the pieces above.
    # This way, the rest of the app never has to build the URL string themselves.
    @property
    def database_url(self) -> str:
        return f"sqlite:///./{self.db_name}.db"
        # In a real Postgres setup this might look like:
        # return f"postgresql://{self.db_user}:{self.db_password}@localhost/{self.db_name}"

    class Config:
        # Tell Pydantic Settings to load values from a .env file automatically
        env_file = ".env"

# Create a single instance of Settings.
# The rest of the app imports this one object — not the class.
settings = Settings()
```

The magic here is `pydantic_settings`. When you call `Settings()`, it doesn't just sit there with the default values. It actively looks for matching environment variables and `.env` file entries, and uses those to fill in the fields. So if your `.env` file contains `DB_USER=postgres`, Pydantic will find it and set `settings.db_user = "postgres"` automatically.

This means your code never reads from the environment directly — it always goes through `settings`. And swapping between environments is as simple as providing a different set of environment variables. Your application code doesn't change at all.

The `database_url` property is a nice pattern too. Instead of constructing that URL string in three different places across the app, you define it once in the config and import `settings.database_url` wherever you need it.

---

## The `.env` File and Why It Never Gets Committed

Your `.env` file lives at the root of the project and looks something like this:

```
APP_NAME=Users API
DEBUG=true
DB_USER=admin
DB_PASSWORD=supersecretpassword123
DB_NAME=users_db
```

This file is your local development configuration. It's the file that contains the actual secrets — the real database password, maybe an API key for a third-party service, a secret key for signing tokens. These values are different on every developer's machine and completely different in production.

Because of this, the `.env` file is listed in `.gitignore`:

```
# .gitignore
.env
__pycache__/
.venv/
*.pyc
```

If you commit `.env` to your git repository, those secrets become part of your git history forever (yes, even if you delete the file later — git history is permanent unless you rewrite it). Anyone with read access to your repo can see your production database password. This is one of the most common security mistakes in early projects, and it's completely avoidable.

When you deploy to the cloud, you don't ship a `.env` file at all. Instead, you set environment variables directly in your cloud provider's dashboard or CI/CD system — AWS has SSM Parameter Store, GCP has Secret Manager, Kubernetes uses Secrets. These services are built for the job and handle encryption, rotation, and access control properly.

---

## Logging: `app/core/logging.py`

Logging is how you know what your app is doing when you're not watching. Without it, debugging a production issue is essentially guesswork. The setup here is deliberately simple — it covers most use cases and you can grow it later.

```python
import logging

def setup_logging():
    # basicConfig sets up the root logger — the parent of all other loggers
    logging.basicConfig(
        # The format for each log line: timestamp, log level, and the message
        format="%(asctime)s - %(levelname)s - %(message)s",
        # Only show INFO and above (DEBUG is more verbose, used during development)
        level=logging.INFO,
    )
```

And in `main.py`, you call it at startup — before any routes are registered:

```python
from app.core.logging import setup_logging

setup_logging()  # Call this first, so everything that starts up after gets logged
```

Using it anywhere in the app looks like this:

```python
import logging

logger = logging.getLogger(__name__)
# __name__ is the module's name (e.g., "app.services.user_service")
# This means log messages automatically include which file they came from

logger.info("Creating new user: %s", user_data.name)
logger.error("Failed to find user with ID: %d", user_id)
```

The simple format `"timestamp - LEVEL - message"` is readable in your terminal and good enough to start. When you move toward a production system that ingests logs into something like Datadog or CloudWatch, you'd switch to structured (JSON) logging. Each log entry becomes a JSON object with fields you can query and filter on. But that's a problem for future you — the simple setup gets you 90% of the value right now.

---

## Dependency Injection: The Wiring System

This is the one concept in this chapter that trips up beginners the most, but once you get it, you'll see why it's so powerful.

**The basic problem:** your route needs a database session. Where does it come from? You could create one at the top of every route function — but then you'd duplicate that logic everywhere, and how would you swap it out during testing? You could make it a global variable — but global state in web apps causes weird, hard-to-diagnose bugs when requests run concurrently.

**FastAPI's solution: dependency injection.** Instead of a route function *creating* the things it needs, it *declares* what it needs and FastAPI handles the creation and cleanup.

Here's the full picture of how everything connects:

```python
# app/database/db.py
def get_db():
    """Creates a database session, yields it, then closes it."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

```python
# app/api/v1/users.py
from fastapi import Depends
from sqlalchemy.orm import Session
from app.database.db import get_db
from app.services.user_service import UserService

# This function creates a UserService using the injected db session.
# It's also a dependency itself — the routes will depend on this.
def get_user_service(db: Session = Depends(get_db)) -> UserService:
    return UserService(db)

# The route declares it needs a UserService — FastAPI figures out the rest.
@router.get("/users")
def get_users(service: UserService = Depends(get_user_service)):
    return service.get_all_users()
```

When a request comes in for `GET /users`, FastAPI works backwards through the dependency chain: "The route needs a `UserService`. A `UserService` needs a `db` session. A `db` session comes from `get_db()`." It calls `get_db()`, creates the session, passes it to `get_user_service()`, which creates the `UserService`, which gets passed into your route function. After the route finishes, FastAPI goes back and runs the `finally` block in `get_db()` to close the session.

You as the developer never manually call any of this. You just declare the dependency with `Depends(...)` and FastAPI handles the entire lifecycle.

---

## Why Dependency Injection Makes Testing So Much Easier

Here's where this really pays off. Because dependencies are declared and not hardcoded, you can swap them out during tests. FastAPI has a built-in mechanism for this:

```python
# In your test file
from fastapi.testclient import TestClient
from app.main import app
from app.api.v1.users import get_user_service
from app.services.user_service import UserService

# Create a test-only version of get_user_service that uses an in-memory SQLite database
def override_get_user_service():
    # Use a test session instead of the real one (more on this in Chapter 4)
    test_db = create_test_session()
    return UserService(test_db)

# Tell FastAPI: "when someone asks for get_user_service, use override_get_user_service instead"
app.dependency_overrides[get_user_service] = override_get_user_service

client = TestClient(app)
```

With two lines — the override and the assignment — your entire test suite now runs against a fresh in-memory database that's completely separate from your production database. No real data gets touched. No test data pollutes production. And this works automatically for every test that uses `get_user_service`, because the override is applied at the app level.

---

## When to Reach for a Full DI Framework

FastAPI's built-in `Depends()` system covers most real-world use cases well, and the advice here is to stick with it until you genuinely feel the pain of not having something more powerful.

A dedicated dependency injection container like `inject` or `dependency-injector` gives you additional features: centralized registration of all dependencies in one place, explicit lifetime management (singleton vs. request-scoped vs. transient), and easier swapping for complex graphs of interconnected dependencies.

The trade-offs are real though. More boilerplate code, an extra mental model for anyone new to the project, and a feeling of over-engineering for anything that isn't a genuinely large, complex application. The rule of thumb used in this project is: start with FastAPI's built-in DI, and only introduce a container when the dependency graph actually becomes painful to manage. Don't add complexity speculatively.

---

## Pulling It Together: The Core Folder

Both `config.py` and `logging.py` live in `app/core/`. This folder is for **cross-cutting concerns** — code that isn't specific to users, or databases, or any particular feature, but is used across the whole application. Think of it as the infrastructure that every other part of the app leans on.

When you need to add something that's similarly global — maybe a global error handler, a shared HTTP client for calling external APIs, or a utility for formatting dates — `core/` is where it belongs. Keep the folder focused; if a file in `core/` is only used by the service layer, it probably belongs in the service layer instead.
