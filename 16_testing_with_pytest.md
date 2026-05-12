# Chapter 16: Testing with pytest — From Zero to Integration Tests

## The Instructor's Honest Disclaimer

Before diving in, the instructor is upfront: he doesn't write tests regularly and considers himself less experienced with testing than the other topics in this course. He's teaching how to get started and understand the concepts — but encourages you to do further research on testing best practices once you have the foundation.

With that said, the value is clear: **automated tests tell you instantly when a code change breaks existing functionality**, instead of finding out when a real user hits an error.

---

## Install pytest

```bash
pip install pytest
```

Run it (even before writing any tests):

```bash
pytest
```

Output: `collected 0 items / no tests ran`

That's expected — we have no tests yet. But now we know it's installed.

---

## Where Tests Go and How pytest Finds Them

pytest uses **auto-discovery** to find tests. It looks for files matching these patterns:
- Files named `test_*.py` (starts with `test_`)
- Files named `*_test.py` (ends with `_test.py`)

Inside those files, it looks for:
- Functions starting with `test_`
- Classes starting with `Test`

**This is why naming matters.** The instructor demonstrates: a file called `mytest.py` with a function called `testing_add()` — pytest finds zero tests. Rename the file to `test_mytest.py` and the function to `test_add()` — pytest finds one test.

Create a `tests/` folder in your project root (not inside `app/`):

```
fastapi/
├── app/
│   └── ...
├── tests/               ← test folder at the root level
│   ├── __init__.py      ← makes it a Python package
│   └── test_*.py        ← test files
```

The `__init__.py` in `tests/` is necessary. Without it, Python can't properly import modules from the test files, and you'll get weird import errors.

---

## Your First Test — Understanding assert

Create `app/calculations.py` (a simple practice module):

```python
def add(num1: int, num2: int):
    return num1 + num2

def subtract(num1: int, num2: int):
    return num1 - num2

def multiply(num1: int, num2: int):
    return num1 * num2

def divide(num1: int, num2: int):
    return num1 / num2
```

Create `tests/test_calculations.py`:

```python
from app.calculations import add, subtract, multiply, divide

def test_add():
    assert add(5, 3) == 8
    # assert evaluates the condition:
    # - if True → nothing happens, test passes
    # - if False → raises an AssertionError, test fails

def test_subtract():
    assert subtract(9, 4) == 5

def test_multiply():
    assert multiply(4, 3) == 12

def test_divide():
    assert divide(20, 5) == 4
```

Run with verbose output:

```bash
pytest -v
```

Four green dots. All pass.

**To see print statements** (hidden by default), add `-s`:

```bash
pytest -v -s
```

**To stop at the first failure** (useful when debugging):

```bash
pytest -x
```

**Intentionally introduce a bug** to see a failure:

```python
def add(num1: int, num2: int):
    return num1 + num2 + 1   # bug!
```

Now `pytest` shows a failure: it asserts `9 == 8` which is False → red F → error output shows exactly which line failed.

Fix the bug, tests go green again.

---

## Parameterize — Testing Multiple Values Without Copying Functions

Instead of writing `test_add_1`, `test_add_2`, `test_add_3` with different inputs, use `@pytest.mark.parametrize`:

```python
import pytest
from app.calculations import add

@pytest.mark.parametrize("num1, num2, expected", [
    (3, 2, 5),        # test case 1: 3 + 2 = 5
    (7, 1, 8),        # test case 2: 7 + 1 = 8
    (12, 4, 16),      # test case 3: 12 + 4 = 16
])
def test_add(num1, num2, expected):
    assert add(num1, num2) == expected
```

The decorator's first argument is a string of comma-separated variable names. The second argument is a list of tuples — one tuple per test case. Each tuple is unpacked into the function parameters.

Running `pytest -v` now shows three separate test runs for `test_add`, labeled by their parameter values.

---

## Testing Classes — Bank Account Example

The instructor creates a `BankAccount` class:

```python
class BankAccount:
    def __init__(self, starting_balance=0):
        self.balance = starting_balance
    
    def deposit(self, amount):
        self.balance += amount
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFunds("Insufficient funds in account")
        self.balance -= amount
    
    def collect_interest(self):
        self.balance *= 1.1

class InsufficientFunds(Exception):
    pass
```

Tests:

```python
from app.calculations import BankAccount, InsufficientFunds

def test_bank_set_initial_amount():
    bank_account = BankAccount(50)
    assert bank_account.balance == 50

def test_bank_default_amount():
    bank_account = BankAccount()
    assert bank_account.balance == 0

def test_withdraw():
    bank_account = BankAccount(50)
    bank_account.withdraw(20)
    assert bank_account.balance == 30

def test_deposit():
    bank_account = BankAccount(50)
    bank_account.deposit(30)
    assert bank_account.balance == 80

def test_collect_interest():
    bank_account = BankAccount(50)
    bank_account.collect_interest()
    # 50 * 1.1 = 55.0 — but floating point!
    assert round(bank_account.balance, 5) == 55
    # Without round(), the comparison might fail because 50 * 1.1 = 55.000000000001 or similar
```

**The floating point gotcha:** The instructor hits `55.00000001 == 55` failing. The fix is `round(bank_account.balance, 5)`. This is a real-world nuance — floating point arithmetic isn't perfectly precise in computers.

### Testing Expected Exceptions

What if you *expect* an error to be raised? Use `pytest.raises`:

```python
def test_insufficient_funds():
    bank_account = BankAccount(50)
    with pytest.raises(InsufficientFunds):
        bank_account.withdraw(200)
```

If `withdraw(200)` raises `InsufficientFunds` → test passes.
If it raises a *different* error → test fails (wrong exception type).
If it raises *no* error → test fails (expected an exception but didn't get one).

Being specific about the exception type matters: if your code has a bug that raises `ZeroDivisionError` instead of `InsufficientFunds`, the test correctly fails.

---

## Fixtures — Reusable Setup Code

Every test is creating a new `BankAccount`. That's repetitive. Fixtures run before each test and provide shared setup:

```python
import pytest
from app.calculations import BankAccount

@pytest.fixture
def zero_bank_account():
    return BankAccount()         # empty account

@pytest.fixture
def bank_account():
    return BankAccount(50)       # account with $50

# Use fixtures by passing them as function arguments
def test_bank_default_amount(zero_bank_account):
    assert zero_bank_account.balance == 0

def test_withdraw(bank_account):
    bank_account.withdraw(20)
    assert bank_account.balance == 30
```

pytest sees `zero_bank_account` as a function argument, finds the fixture with that name, calls it, and passes the result to your test.

**Fixture scopes** control how often the fixture runs:

- `@pytest.fixture` → runs before every test function that uses it (default)
- `@pytest.fixture(scope="module")` → runs once per test file
- `@pytest.fixture(scope="session")` → runs once for the entire test run

Default (function scope) is safest — each test gets a fresh, isolated setup.

---

## Testing FastAPI Routes — The Test Client

FastAPI provides a test client that lets you make HTTP requests to your app without running a real server:

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_root():
    res = client.get("/")
    assert res.status_code == 200
    assert res.json() == {"message": "Hello World"}
```

`client.get("/")` sends a GET request to your app. `res.status_code` and `res.json()` work just like the `requests` library.

---

## Setting Up a Separate Test Database

**Critical:** Never run tests against your development or production database. Tests create, modify, and delete data. Tests should run against an isolated throwaway database.

Create `tests/database.py`:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.config import settings

SQLALCHEMY_TEST_DATABASE_URL = (
    f"postgresql://{settings.database_username}:{settings.database_password}"
    f"@{settings.database_hostname}/{settings.database_name}_test"
)
# Note: appends "_test" to your database name
# Your dev database: "fastapi"
# Your test database: "fastapi_test"
# Make sure "fastapi_test" exists in PostgreSQL!

engine = create_engine(SQLALCHEMY_TEST_DATABASE_URL)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
```

Create the test database in PostgreSQL:

```sql
CREATE DATABASE fastapi_test;
```

---

## The conftest.py File — Shared Fixtures

Create `tests/conftest.py`. **This file is special**: pytest automatically loads it, and any fixtures defined here are available to all test files in the package without needing to import them.

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.main import app
from app import models
from app.config import settings
from app.database import get_db
from app.oauth2 import create_access_token

SQLALCHEMY_TEST_DATABASE_URL = (
    f"postgresql://{settings.database_username}:{settings.database_password}"
    f"@{settings.database_hostname}/{settings.database_name}_test"
)

engine = create_engine(SQLALCHEMY_TEST_DATABASE_URL)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@pytest.fixture
def session():
    """
    Creates all tables, yields a database session, then drops all tables.
    Fresh database for every test.
    """
    models.Base.metadata.drop_all(bind=engine)  # clean up before test
    models.Base.metadata.create_all(bind=engine) # create fresh tables
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()

@pytest.fixture
def client(session):
    """
    Returns a FastAPI test client that uses the test database.
    Depends on 'session' so the test database is ready before the client is created.
    """
    def override_get_db():
        try:
            yield session
        finally:
            session.close()
    
    # Override the dependency: replace get_db with our test version
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
```

### The Dependency Override Pattern

`app.dependency_overrides[get_db] = override_get_db` is how you tell FastAPI: "When any route asks for `get_db`, use `override_get_db` instead."

This means your routes still work exactly as written — they still call `Depends(get_db)` — but the database they get is the test database. You don't change any route code. You just swap the dependency at the test level.

This is why setting up the database as a dependency injection was so important back in Chapter 6.

---

## The Fixture Chain (Crucial to Understand)

The `client` fixture depends on `session`. The `session` fixture drops and recreates tables. This means every test gets:
1. Fresh tables (no leftover data from previous tests)
2. A test database session (not your dev database)
3. A test client wired to that session

**The scope problem the instructor hits:**

```python
def test_create_user():
    # creates a user named "hello123@gmail.com"
    ...

def test_login_user():
    # tries to log in as "hello123@gmail.com"
    # FAILS — user doesn't exist!
    ...
```

Why? Because `session` has function scope (default). After `test_create_user` finishes, the fixture tears down, dropping all tables. When `test_login_user` runs, it gets fresh empty tables — the user from the previous test is gone.

**Wrong fix:** Change `scope="module"` on the `session` fixture. Then tests depend on each other's side effects, which is bad practice.

**Right fix:** Use fixtures to set up required data for each test independently.

---

## The test_user Fixture and Authorized Client

Add to `conftest.py`:

```python
@pytest.fixture
def test_user(client):
    """Creates a test user before the test runs. Returns user data including password."""
    user_data = {"email": "hello123@gmail.com", "password": "password123"}
    res = client.post("/users/", json=user_data)
    assert res.status_code == 201
    new_user = res.json()
    new_user["password"] = user_data["password"]  # add plain password (not in response)
    return new_user

@pytest.fixture
def token(test_user):
    """Creates a JWT token for test_user without going through the login endpoint."""
    return create_access_token(data={"user_id": test_user["id"]})

@pytest.fixture
def authorized_client(client, token):
    """A test client pre-configured with a valid Authorization header."""
    client.headers = {
        **client.headers,                          # keep existing headers
        "Authorization": f"Bearer {token}"         # add auth header
    }
    return client
```

Now any test that needs an authenticated user just uses `authorized_client`:

```python
def test_get_all_posts(authorized_client, test_posts):
    res = authorized_client.get("/posts/")
    assert res.status_code == 200
```

No manual login, no token copying. The fixture chain handles it:
- `authorized_client` → calls `client` + `token`
- `token` → calls `test_user`
- `test_user` → calls `client`
- `client` → calls `session`
- `session` → creates tables

---

## Test Files Structure

The instructor ends up with:

```
tests/
├── __init__.py
├── conftest.py              ← shared fixtures (session, client, test_user, token, authorized_client, test_posts)
├── test_calculations.py     ← basic function tests (used for learning)
├── test_users.py            ← user creation and login tests
├── test_posts.py            ← all post CRUD tests
└── test_votes.py            ← voting tests
```

---

## Complete Test Examples

### test_users.py

```python
from app import schemas

def test_create_user(client):
    res = client.post("/users/", json={
        "email": "hello123@gmail.com",
        "password": "password123"
    })
    new_user = schemas.UserResponse(**res.json())
    assert new_user.email == "hello123@gmail.com"
    assert res.status_code == 201

def test_login_user(test_user, client):
    res = client.post("/login", data={
        "username": test_user["email"],
        "password": test_user["password"]
    })
    login_res = schemas.Token(**res.json())
    assert res.status_code == 200
    assert login_res.token_type == "bearer"
    # Could also decode the token and verify user_id here

@pytest.mark.parametrize("email, password, status_code", [
    ("wrongemail@gmail.com", "password123", 403),
    ("hello123@gmail.com", "wrongpassword", 403),
    ("wrongemail@gmail.com", "wrongpassword", 403),
    (None, "password123", 422),     # missing email → validation error
    ("hello123@gmail.com", None, 422),  # missing password → validation error
])
def test_incorrect_login(test_user, client, email, password, status_code):
    res = client.post("/login", data={
        "username": email,
        "password": password
    })
    assert res.status_code == status_code
```

### test_posts.py (key examples)

```python
import pytest
from app import schemas

# Add to conftest.py:
# @pytest.fixture
# def test_posts(test_user, session):
#     posts_data = [
#         {"title": "First Title", "content": "First Content", "owner_id": test_user["id"]},
#         {"title": "Second Title", "content": "Second Content", "owner_id": test_user["id"]},
#         {"title": "Third Title", "content": "Third Content", "owner_id": test_user["id"]},
#     ]
#     posts = list(map(lambda post: models.Post(**post), posts_data))
#     session.add_all(posts)
#     session.commit()
#     return session.query(models.Post).all()

def test_get_all_posts(authorized_client, test_posts):
    res = authorized_client.get("/posts/")
    assert res.status_code == 200
    assert len(res.json()) == len(test_posts)

def test_unauthorized_user_get_posts(client, test_posts):
    res = client.get("/posts/")
    assert res.status_code == 401

def test_get_one_post(authorized_client, test_posts):
    res = authorized_client.get(f"/posts/{test_posts[0].id}")
    post = schemas.PostVoteResponse(**res.json())
    assert post.Post.id == test_posts[0].id
    assert res.status_code == 200

def test_get_one_post_not_exist(authorized_client, test_posts):
    res = authorized_client.get("/posts/88888")
    assert res.status_code == 404

@pytest.mark.parametrize("title, content, published", [
    ("awesome new title", "awesome new content", True),
    ("favorite pizza", "I love pepperoni", False),
    ("tallest skyscrapers", "work in progress", True),
])
def test_create_post(authorized_client, test_user, title, content, published):
    res = authorized_client.post("/posts/", json={
        "title": title,
        "content": content,
        "published": published
    })
    created_post = schemas.PostResponse(**res.json())
    assert res.status_code == 201
    assert created_post.title == title
    assert created_post.content == content
    assert created_post.published == published
    assert created_post.owner_id == test_user["id"]

def test_delete_post(authorized_client, test_posts):
    res = authorized_client.delete(f"/posts/{test_posts[0].id}")
    assert res.status_code == 204

def test_delete_post_non_exist(authorized_client, test_posts):
    res = authorized_client.delete("/posts/88888")
    assert res.status_code == 404

def test_delete_other_user_post(authorized_client, test_posts, test_user2, session):
    # test_user2 is a second user whose post we're trying to delete
    # You'd need to create test_user2 fixture in conftest.py
    res = authorized_client.delete(f"/posts/{test_posts[3].id}")
    assert res.status_code == 403
```

---

## Running All Tests

```bash
pytest                    # run everything
pytest -v                 # verbose (show each test name)
pytest -v -s              # verbose + show print statements
pytest tests/test_posts.py  # run one file only
pytest -x                 # stop at first failure
pytest --disable-warnings # hide deprecation warnings (cleaner output)
```

The instructor ends with **46 tests all passing**. That's the full test suite covering users, posts (all CRUD), and votes.
