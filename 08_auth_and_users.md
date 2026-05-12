# Chapter 8: Authentication, JWT Tokens, and Environment Variables

## Why Authentication Matters

Right now, anyone can create, update, and delete any post on our API. There's no concept of ownership — you can delete someone else's post, you can update anyone's content. That's not how real applications work.

Authentication solves two problems:
1. **Who are you?** — Verify that you are who you claim to be (login)
2. **What are you allowed to do?** — Control access based on identity (authorization)

This chapter covers the full authentication flow: hashing passwords, logging in, generating JWT tokens, protecting routes, and owning your posts.

---

## Hashing Passwords — Never Store Plain Text

When a user registers with password "password123", you must **never** store "password123" in your database. If your database is ever compromised, every user's password would be exposed.

Instead, you store a **hash** of the password. A hash is a one-way mathematical transformation. "password123" might become `$2b$12$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQoeG6Lruj3vjPGga31lW`.

Key properties of hashing:
- The same input always produces the same hash (deterministic)
- You cannot reverse a hash back to the original input (one-way)
- Even a tiny change in the input produces a completely different hash
- Two different inputs almost never produce the same hash

When a user tries to log in with "password123", you hash what they sent and compare the two hashes. If they match, the passwords are equal. You never need to see or store the actual password.

Install the hashing library:

```bash
pip install passlib[bcrypt]
```

Create `app/utils.py` to hold your utility functions:

```python
from passlib.context import CryptContext

# Tell passlib which hashing algorithm to use
# bcrypt is the industry standard for password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash(password: str):
    """Hash a plain-text password. Call this when a user registers."""
    return pwd_context.hash(password)

def verify(plain_password: str, hashed_password: str):
    """
    Verify a login attempt.
    Hashes plain_password and compares it to hashed_password.
    Returns True if they match, False if not.
    """
    return pwd_context.verify(plain_password, hashed_password)
```

Update the user registration route to hash the password:

```python
from .. import utils

@router.post("/", status_code=201, response_model=schemas.UserResponse)
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    # Hash the password BEFORE creating the user object
    user.password = utils.hash(user.password)
    
    new_user = models.User(**user.dict())
    db.add(new_user)
    db.commit()
    db.refresh(new_user)
    return new_user
```

Now when you create a user and check your database, you'll see something like `$2b$12$...` in the password column instead of the plain text password.

---

## JWT Authentication — The Big Picture

**JWT** (JSON Web Token) is a standard for creating tokens that represent identity. It's the most common authentication method for APIs.

Here's the complete flow:

1. User sends their email and password to `POST /login`
2. Your API looks up the user by email in the database
3. Your API hashes the submitted password and compares it to the stored hash
4. If they match: create a JWT token containing the user's ID, sign it, return it
5. User stores the token (frontend stores it in memory, localStorage, cookies, etc.)
6. For any protected request, user includes the token in the `Authorization` header
7. Your API extracts the token, verifies it's valid, extracts the user ID
8. If valid: process the request. If not: return 401 Unauthorized

The beautiful part: **your server stores nothing**. There's no session table, no login record. The token itself carries all the information needed to verify identity. This is called **stateless authentication**.

---

## What's Inside a JWT Token?

A JWT looks like gibberish: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMjMsImV4cCI6MTcwNTMzNTg3MX0.abc123`

It's actually three base64-encoded parts separated by dots:

**Header** (metadata):
```json
{"alg": "HS256", "typ": "JWT"}
```

**Payload** (your custom data):
```json
{"user_id": 123, "exp": 1705335871}
```

**Signature** (data integrity verification): a hash of (header + payload + your secret key)

**Important**: The token is NOT encrypted. Anyone can decode it and read the header and payload. However, without your secret key, nobody can create a valid signature. So they can read the data, but they can't forge a valid token or change the payload without detection.

This means: **never put sensitive information in the payload**. User IDs are fine. Passwords, credit card numbers, personal data — never.

---

## Setting Up JWT — Installation and Configuration

Install the JWT library:

```bash
pip install python-jose[cryptography]
```

Create `app/oauth2.py`:

```python
from jose import JWTError, jwt
from datetime import datetime, timedelta
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session
from . import schemas, database, models

# These should come from environment variables (we'll fix this soon)
SECRET_KEY = "09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

# This tells FastAPI where users can get a token (used in docs)
# When a request comes in, FastAPI will look for the token at the Authorization header
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")

def create_access_token(data: dict):
    """
    Create a JWT token containing the given data.
    Automatically adds an expiration time.
    """
    to_encode = data.copy()  # don't modify the original dict
    
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})  # add expiration to the payload
    
    # jwt.encode creates the actual token string
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def verify_access_token(token: str, credentials_exception):
    """
    Verify a JWT token.
    - Checks the signature (nobody tampered with it)
    - Checks the expiration (token hasn't expired)
    - Extracts and returns the user_id from the payload
    """
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        # algorithms is a list because you could support multiple — we just use one
        
        user_id: str = payload.get("user_id")  # extract our custom data from payload
        
        if user_id is None:
            raise credentials_exception
        
        token_data = schemas.TokenData(id=str(user_id))
    except JWTError:
        raise credentials_exception
    
    return token_data

def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: Session = Depends(database.get_db)
):
    """
    This is a dependency that extracts and verifies the current user from the token.
    Add it to any route that requires authentication.
    """
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},  # tells client it needs a Bearer token
    )
    
    token_data = verify_access_token(token, credentials_exception)
    
    # Fetch the actual user from the database using the ID in the token
    user = db.query(models.User).filter(models.User.id == token_data.id).first()
    
    return user   # this user object will be passed to any route that uses this dependency
```

Add these schemas to `schemas.py`:

```python
class Token(BaseModel):
    """Schema for the login response"""
    access_token: str
    token_type: str

class TokenData(BaseModel):
    """Schema for the data we store inside the JWT payload"""
    id: Optional[str] = None
```

---

## The Login Route

Create `app/routers/auth.py`:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.orm import Session
from .. import database, models, utils, oauth2, schemas

router = APIRouter(tags=["Authentication"])

@router.post("/login", response_model=schemas.Token)
def login(
    user_credentials: OAuth2PasswordRequestForm = Depends(),
    db: Session = Depends(database.get_db)
):
    """
    OAuth2PasswordRequestForm automatically extracts:
    - user_credentials.username (we use this as the email)
    - user_credentials.password
    from FORM DATA (not JSON body — this is important for Postman)
    """
    
    # Step 1: Find the user by email
    user = db.query(models.User)\
        .filter(models.User.email == user_credentials.username)\
        .first()
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid Credentials"
        )
    
    # Step 2: Verify the password
    if not utils.verify(user_credentials.password, user.password):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid Credentials"
        )
    
    # Step 3: Create and return a JWT token
    access_token = oauth2.create_access_token(data={"user_id": user.id})
    
    return {"access_token": access_token, "token_type": "bearer"}
```

Why `403 Forbidden` instead of `404 Not Found` for wrong credentials? Security best practice: don't tell attackers whether an email exists in your system. "Invalid Credentials" for both wrong email and wrong password gives them no extra information to work with.

Why `OAuth2PasswordRequestForm`? FastAPI's built-in form handler for standard OAuth2 login forms. It expects **form data** (not JSON), meaning in Postman you use the "form-data" or "x-www-form-urlencoded" body type, or go to the Authorization tab and use the "Bearer Token" type. The data fields are `username` and `password` — even though we're using email as the username.

Register the router in `main.py`:

```python
from .routers import post, user, auth

app.include_router(post.router)
app.include_router(user.router)
app.include_router(auth.router)
```

---

## Protecting Routes

Now that we can generate tokens, let's require them on sensitive routes. In your posts router:

```python
from .. import oauth2

@router.post("/", status_code=201, response_model=schemas.PostResponse)
def create_post(
    post: schemas.PostCreate,
    db: Session = Depends(get_db),
    current_user = Depends(oauth2.get_current_user)  # ← add this dependency
):
    # current_user is the full User object from the database
    # If the token is missing or invalid, FastAPI automatically returns 401
    # Your code only runs if the token is valid
    
    new_post = models.Post(owner_id=current_user.id, **post.dict())
    # Automatically set the owner to whoever is making the request!
    db.add(new_post)
    db.commit()
    db.refresh(new_post)
    return new_post
```

`Depends(oauth2.get_current_user)` does everything automatically:
1. Looks for an `Authorization: Bearer <token>` header in the request
2. If missing → returns 401 immediately, your code never runs
3. If present → calls `get_current_user()`, which verifies the token and fetches the user
4. If token invalid or expired → returns 401
5. If everything checks out → your function runs with `current_user` available

Add the same dependency to delete and update routes:

```python
@router.delete("/{id}", status_code=204)
def delete_post(
    id: int,
    db: Session = Depends(get_db),
    current_user = Depends(oauth2.get_current_user)
):
    post_query = db.query(models.Post).filter(models.Post.id == id)
    post = post_query.first()
    
    if post is None:
        raise HTTPException(status_code=404, detail=f"Post with id {id} not found")
    
    # Only the owner can delete their own post
    if post.owner_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Not authorized to perform requested action"
        )
    
    post_query.delete(synchronize_session=False)
    db.commit()
```

The ownership check (`post.owner_id != current_user.id`) prevents users from deleting other people's posts. Add the same check to the update route.

---

## Testing Authentication in Postman

**Step 1: Register a user**
- POST to `{{URL}}/users`
- Body (JSON): `{"email": "test@example.com", "password": "password123"}`
- Should get 201 back with the user's email and ID (no password)

**Step 2: Log in**
- POST to `{{URL}}/login`
- Body: go to the **Body** tab → **form-data** (or x-www-form-urlencoded)
  - Key: `username`, Value: `test@example.com`
  - Key: `password`, Value: `password123`
- Should get back: `{"access_token": "eyJ...", "token_type": "bearer"}`

**Step 3: Use the token**
- For any protected route, go to the **Authorization** tab
- Type: **Bearer Token**
- Token: paste the access_token value

**Step 4: Try without a token**
- Remove the Authorization header
- Try creating a post
- Should get 401 Unauthorized

**Automate the token**: In the Login request's Tests tab, add:
```javascript
pm.environment.set("jwt", pm.response.json().access_token)
```
Then in all protected requests, use `{{jwt}}` as the Bearer Token. Whenever you log in, all other requests automatically get the new token.

---

## Token Expiration Testing

The token's expiration time is set in `oauth2.py` (`ACCESS_TOKEN_EXPIRE_MINUTES`). To test it:

1. Temporarily set `ACCESS_TOKEN_EXPIRE_MINUTES = 1` (1 minute)
2. Log in and get a token
3. Use it — it works
4. Wait 1 minute
5. Use it again — should get "Could not validate credentials" (401)

Change it back to 60 or 30 minutes after testing.

---

## Environment Variables — Stop Hardcoding Secrets

Right now your code has hardcoded values like:

```python
SECRET_KEY = "09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7"
# in oauth2.py

SQLALCHEMY_DATABASE_URL = "postgresql://postgres:password123@localhost/fastapi"
# in database.py
```

This is dangerous and inflexible:
- **Dangerous**: If this code gets pushed to GitHub, your secrets are public. Forever. Git history remembers everything.
- **Inflexible**: Your production server has a different database URL, different credentials. You'd have to change the code for every environment.

**Environment variables** are the solution. They're values stored on the operating system — separate from your code. Each machine (your laptop, the staging server, the production server) has its own set of environment variables, so the same code behaves differently in each environment.

---

## Setting Up Configuration with Pydantic Settings

Install:

```bash
pip install pydantic-settings
```

Create `app/config.py`:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    """
    Pydantic reads all these fields from environment variables automatically.
    Variable names are case-insensitive: DATABASE_HOSTNAME works for database_hostname.
    """
    database_hostname: str
    database_port: str
    database_password: str
    database_name: str
    database_username: str
    secret_key: str
    algorithm: str
    access_token_expire_minutes: int   # Pydantic automatically converts string "30" to int 30
    
    class Config:
        env_file = ".env"  # also load from a .env file if it exists

# Create one instance — import this everywhere instead of the class
settings = Settings()
```

Create a `.env` file in your project root (the folder that contains `app/`):

```
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_PASSWORD=password123
DATABASE_NAME=fastapi
DATABASE_USERNAME=postgres
SECRET_KEY=09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

**Critical**: Add `.env` to your `.gitignore` file immediately:

```
# .gitignore
.env
__pycache__/
venv/
*.pyc
```

The `.env` file contains your real passwords and secrets. It should never be committed to git. When you deploy to production, you'll set these as actual environment variables on the server (AWS SSM Parameter Store, Heroku Config Vars, Kubernetes Secrets, etc.) — not by uploading a `.env` file.

---

## Using the Settings

Update `database.py` to use settings:

```python
from .config import settings

SQLALCHEMY_DATABASE_URL = (
    f"postgresql://{settings.database_username}:{settings.database_password}"
    f"@{settings.database_hostname}/{settings.database_name}"
)
```

Update `oauth2.py`:

```python
from .config import settings

SECRET_KEY = settings.secret_key
ALGORITHM = settings.algorithm
ACCESS_TOKEN_EXPIRE_MINUTES = settings.access_token_expire_minutes
```

Now your actual credentials never appear in code. The code just knows "read it from the settings." The settings reads from environment variables (or the `.env` file in development). Different environments, different values — same code.

**Validation bonus**: If any environment variable is missing, Pydantic will throw a clear error at startup: "field required: DATABASE_PASSWORD". This catches configuration mistakes before your app starts serving requests, rather than mysteriously failing later when a request tries to use the missing value.

---

## Adding owner_id to Posts

Now that users exist and authentication works, posts need to know who created them. Add the `owner_id` column to the Post model:

```python
# in models.py
from sqlalchemy import Column, Integer, String, Boolean, ForeignKey
from sqlalchemy.orm import relationship

class Post(Base):
    __tablename__ = "posts"
    
    id = Column(Integer, primary_key=True, nullable=False)
    title = Column(String, nullable=False)
    content = Column(String, nullable=False)
    published = Column(Boolean, server_default='TRUE', nullable=False)
    created_at = Column(TIMESTAMP(timezone=True), nullable=False, server_default=text('now()'))
    
    owner_id = Column(Integer, ForeignKey("users.id", ondelete="CASCADE"), nullable=False)
    # ForeignKey("users.id"): this column links to the id column of the users table
    # ondelete="CASCADE": if the user is deleted, delete all their posts too
    # nullable=False: every post MUST have an owner
    
    owner = relationship("User")
    # This tells SQLAlchemy: "when I fetch a Post, also fetch the associated User"
    # This is NOT a database column — it's a Python-level convenience
    # After querying a post, you can access post.owner to get the full User object
```

Since you added a new column, you need to drop and recreate the `posts` table (in development only). In pgAdmin, right-click the `posts` table → Drop → Yes, then restart your FastAPI app. SQLAlchemy will recreate the table with the new column.

Update `PostResponse` schema to include the owner information:

```python
class PostResponse(PostBase):
    id: int
    created_at: datetime
    owner_id: int
    owner: UserResponse   # nested — returns the full user object
    
    class Config:
        orm_mode = True
```

Now when you retrieve posts, each one automatically includes the owner's information. The `relationship()` in the model makes SQLAlchemy automatically fetch the associated user — no extra queries needed in your route code.
