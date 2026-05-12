# Chapter 2: FastAPI Basics — Path Operations, HTTP Methods, and Pydantic

## Understanding Path Operations

In FastAPI, the combination of an HTTP method and a URL path is called a **path operation**. You'll also hear the term "route" — they mean the same thing. Every API is just a collection of path operations. When someone sends a request to your API, FastAPI looks at the URL and the HTTP method and finds the matching path operation to run.

A path operation has two parts: a **decorator** and a **function**.

```python
@app.get("/")          # ← the decorator (HTTP method + URL path)
def root():            # ← the function (the logic that runs)
    return {"message": "Hello World"}
```

The decorator does the magic. Without it, `root()` is just a boring Python function. With the decorator, it becomes a live API endpoint that responds to real HTTP requests.

The function name (`root`, `get_posts`, `create_user`) doesn't affect how the API works at all. It's just a label for you to read. You could name it `banana` and the API would work exactly the same. That said, use descriptive names — when you have 20 routes, you'll thank yourself for naming them clearly.

---

## HTTP Methods — The Vocabulary of the Web

Every HTTP request has a **method** that tells the server what kind of action is being requested. Think of it as a verb. The four you'll use constantly:

**GET** — "Give me data." Used for reading/retrieving information. When you go to a website in your browser, it sends a GET request. No data is sent in the body — you're just asking for something.

**POST** — "Here's data, do something with it." Used for creating things. When you fill out a form and click Submit, a POST request is typically sent. The data you're submitting travels in the request body.

**PUT** — "Here's updated data for an existing thing." Used for updating. Replaces the entire resource with what you send. You must include all fields, even the ones you're not changing.

**DELETE** — "Remove this thing." Used for deletion. Usually includes the ID of the thing you want to delete in the URL.

In FastAPI, you specify the method through the decorator:

```python
@app.get("/posts")       # handles GET requests to /posts
@app.post("/posts")      # handles POST requests to /posts
@app.put("/posts/{id}")  # handles PUT requests to /posts/{id}
@app.delete("/posts/{id}") # handles DELETE requests to /posts/{id}
```

---

## Order Matters

FastAPI reads your path operations from top to bottom and stops at the first match. This is important to understand because it can cause subtle bugs.

```python
@app.get("/posts/latest")   # this route...
def get_latest_post():
    return {"data": "latest post"}

@app.get("/posts/{id}")     # ...must come BEFORE this one
def get_post(id: int):
    return {"data": id}
```

If you put `@app.get("/posts/{id}")` above `@app.get("/posts/latest")`, then when someone requests `/posts/latest`, FastAPI will match it to the `{id}` route and try to convert the word "latest" into an integer — which will fail.

The rule: more specific routes go above more general routes. Put exact paths before paths with variables.

---

## Postman — Your API Testing Tool

So far we've been testing our API by opening a web browser and going to URLs. That works fine for GET requests, but your browser can't easily send POST, PUT, or DELETE requests, and it can't attach data in the request body. You'd have to build an entire frontend just to test your own API — that's absurd.

**Postman** is the solution. It's a desktop application that lets you construct any kind of HTTP request you want. You specify the method, the URL, the headers, the body — everything. Then you hit Send and see the response.

Download it at postman.com. Once installed:

1. Hit the **+** button to create a new request tab
2. Select the HTTP method from the dropdown (GET, POST, etc.)
3. Type your URL in the address bar
4. Hit **Send**

For our local development server, the base URL is always `http://127.0.0.1:8000`.

To send a GET request to your posts endpoint:
- Method: GET
- URL: `http://127.0.0.1:8000/posts`
- Hit Send

You'll see the JSON response in the panel below. Much cleaner than a browser.

**Save your requests**: In Postman, you can organize requests into Collections. Create a collection called "FastAPI Course" and save each request as you build them. That way you don't have to retype URLs constantly.

---

## POST Requests — Sending Data to the Server

A GET request says "give me data." A POST request says "here's some data, do something with it." The difference is that POST requests carry a **body** — a chunk of data attached to the request.

Let's create a route that accepts POST requests:

```python
@app.post("/posts")
def create_post(payload: dict = Body(...)):
    # payload is a Python dictionary containing whatever the user sent
    print(payload)
    return {"new_post": f"title: {payload['title']}, content: {payload['content']}"}
```

The `Body(...)` part tells FastAPI to look in the request body and extract the data. The `...` means it's required — if the body is missing, FastAPI returns an error.

In Postman, to send data in the body of a POST request:
1. Create a new request, set method to POST
2. Set URL to `http://127.0.0.1:8000/posts`
3. Click the **Body** tab
4. Select **raw** and change the dropdown from "Text" to **JSON**
5. Type your data:

```json
{
    "title": "Top Beaches in Florida",
    "content": "Check out these awesome beaches"
}
```

6. Hit Send

FastAPI extracts that JSON from the body and converts it to a Python dictionary for you. The `payload` variable in your function will contain `{"title": "Top Beaches in Florida", "content": "Check out these awesome beaches"}`.

---

## The Problem with Raw Dictionaries

Extracting data from raw dictionaries works, but it has serious problems:

1. **No validation** — the client can send literally anything. Empty strings, wrong data types, missing fields, extra fields — your code has to deal with all of it manually.
2. **No schema** — there's no documented contract between your API and whoever is calling it. The client has to guess what fields to send.
3. **Verbose extraction** — getting each field requires `payload['title']`, `payload['content']`, etc. With 20 fields, that's a lot of manual work.

The solution is **Pydantic**.

---

## Pydantic — Schema Validation Made Easy

Pydantic is a Python library for data validation. It lets you define the exact shape that data should have — what fields exist, what types they are, whether they're required — and then it validates incoming data against that shape automatically.

FastAPI uses Pydantic under the hood, and it's already installed (it came with `pip install fastapi[all]`).

Here's how you define a schema:

```python
from pydantic import BaseModel

class Post(BaseModel):
    title: str        # required, must be a string
    content: str      # required, must be a string
    published: bool = True   # optional, defaults to True if not provided
```

This `Post` class is your schema. It says: "whenever I want to create a post, I expect exactly this data." Now use it in your route:

```python
@app.post("/posts")
def create_post(post: Post):
    # post is now a Post object, not a raw dictionary
    print(post.title)     # access fields with dot notation
    print(post.content)
    print(post.published)
    return {"data": post}
```

When FastAPI sees `post: Post` in the function signature, it automatically:
1. Reads the request body
2. Parses it as JSON
3. Validates that it matches the `Post` schema
4. Creates a `Post` object with all the data
5. Passes it to your function

If the data doesn't match — missing a required field, wrong type — FastAPI automatically returns a `422 Unprocessable Entity` error with a clear explanation of what went wrong. You don't write any validation code yourself.

---

## What Happens With Validation

Let's say your `Post` schema requires `title` and `content`. If the client sends:

```json
{
    "content": "some content"
}
```

FastAPI automatically responds with:

```json
{
    "detail": [
        {
            "loc": ["body", "title"],
            "msg": "field required",
            "type": "value_error.missing"
        }
    ]
}
```

No code from you required. Pydantic handles it.

And if they send extra fields that aren't in your schema, Pydantic just ignores them — your function only sees what you defined.

---

## Optional Fields and Default Values

Sometimes you want a field to be optional — either with a default value or completely optional (defaulting to `None`):

```python
from typing import Optional
from pydantic import BaseModel

class Post(BaseModel):
    title: str
    content: str
    published: bool = True          # optional — defaults to True
    rating: Optional[int] = None    # completely optional — defaults to None
```

`published: bool = True` means: if the client doesn't send `published`, use `True`. But if they do send it, use whatever they sent.

`rating: Optional[int] = None` means: this field doesn't have to exist at all. If it's missing, `rating` will be `None`. If it is sent, it must be an integer.

---

## Converting a Pydantic Model to a Dictionary

Pydantic models have a `.dict()` method that converts the object back into a regular Python dictionary. This is useful when you need to store the data or pass it somewhere that expects a dict:

```python
@app.post("/posts")
def create_post(post: Post):
    post_dict = post.dict()
    # post_dict is now: {"title": "...", "content": "...", "published": True, "rating": None}
    return {"data": post_dict}
```

You'll use this a lot when working with databases — most database operations expect dictionaries, not Pydantic objects.

---

## CRUD — The Four Operations Every App Needs

**CRUD** stands for **Create, Read, Update, Delete**. These are the four fundamental operations of any data-driven application. A social media app needs to:

- **Create** posts (write a new post)
- **Read** posts (view existing posts)
- **Update** posts (edit a post you wrote)
- **Delete** posts (remove a post)

There are standard URL and method conventions for CRUD APIs that developers across the industry follow. Following these conventions makes your API predictable and easy to use:

| Operation | HTTP Method | URL | What it does |
|-----------|-------------|-----|-------------|
| Create | POST | `/posts` | Create a new post |
| Read (all) | GET | `/posts` | Get all posts |
| Read (one) | GET | `/posts/{id}` | Get one post by its ID |
| Update | PUT | `/posts/{id}` | Update a specific post |
| Delete | DELETE | `/posts/{id}` | Delete a specific post |

A few important things to notice:

**Always use the plural form** — it's `/posts` not `/post`. This is standard convention for APIs.

**IDs go in the URL** — when you want to operate on a specific item, you put its ID directly in the URL path: `/posts/42`. This is called a **path parameter**.

**PUT vs PATCH** — PUT means you're sending the entire updated object (all fields). PATCH means you're sending only the fields you want to change. The course uses PUT for simplicity.

---

## Path Parameters

A path parameter is a variable embedded in the URL. You define it with curly braces:

```python
@app.get("/posts/{id}")
def get_post(id: int):
    # id is automatically extracted from the URL and passed to the function
    # if the URL is /posts/42, then id = 42
    return {"post_id": id}
```

By specifying `id: int`, you're telling FastAPI to validate that whatever is in that URL segment can be converted to an integer. If someone requests `/posts/abc`, FastAPI automatically returns a validation error without your code ever running.

Without the type annotation (`def get_post(id)`), the `id` would always be a string. With `int`, FastAPI handles the conversion for you.

---

## HTTP Status Codes

Every HTTP response includes a **status code** — a three-digit number that tells the client what happened. You've definitely seen these before even if you didn't know their names:

- **200 OK** — default success, everything worked
- **201 Created** — something was successfully created (use this for POST responses)
- **204 No Content** — success but no data to return (use this for DELETE responses)
- **404 Not Found** — the resource doesn't exist
- **422 Unprocessable Entity** — validation failed (FastAPI sends this automatically)
- **500 Internal Server Error** — something went wrong on the server side

By default, FastAPI returns 200 for all successful responses. To change the default status code for a specific route:

```python
@app.post("/posts", status_code=201)
def create_post(post: Post):
    return {"data": post}
```

You can also use FastAPI's built-in `status` module to avoid hardcoding numbers:

```python
from fastapi import FastAPI, status

@app.post("/posts", status_code=status.HTTP_201_CREATED)
def create_post(post: Post):
    return {"data": post}
```

This is cleaner and more readable.

---

## Raising HTTP Exceptions

What do you do when something goes wrong — like when someone requests a post that doesn't exist? You **raise an HTTP exception**:

```python
from fastapi import FastAPI, HTTPException, status

@app.get("/posts/{id}")
def get_post(id: int):
    # pretend we looked up the post and didn't find it
    post = find_post(id)
    
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} was not found"
        )
    
    return {"data": post}
```

`HTTPException` takes two arguments:
- `status_code` — the HTTP status code to send back
- `detail` — a message explaining what went wrong

When you `raise` this exception, FastAPI immediately stops running your function, sends the error response to the client, and doesn't execute any code below the `raise` line.

---

## Putting It All Together — In-Memory CRUD

Before we connect a real database, let's build the full CRUD API using a Python list to store posts in memory. This is temporary — every time the server restarts, all data is lost — but it's the fastest way to understand the routing concepts before adding database complexity.

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel
from typing import Optional
import random

app = FastAPI()

# Our "database" for now — just a Python list
my_posts = [
    {"title": "Title of Post 1", "content": "Content of Post 1", "id": 1},
    {"title": "Favorite Foods", "content": "Pizza and Burgers", "id": 2}
]

class Post(BaseModel):
    title: str
    content: str
    published: bool = True
    rating: Optional[int] = None

def find_post(id):
    """Helper function — loops through my_posts and returns the post with matching id"""
    for p in my_posts:
        if p["id"] == id:
            return p

def find_index_post(id):
    """Helper function — returns the INDEX (position) of the post with matching id"""
    for i, p in enumerate(my_posts):
        if p["id"] == id:
            return i

# ── GET ALL POSTS ──────────────────────────────────────────────────────────────
@app.get("/posts")
def get_posts():
    return {"data": my_posts}

# ── CREATE A POST ──────────────────────────────────────────────────────────────
@app.post("/posts", status_code=status.HTTP_201_CREATED)
def create_post(post: Post):
    post_dict = post.dict()
    # generate a random ID (the database will do this for us later)
    post_dict["id"] = random.randrange(0, 10000000)
    my_posts.append(post_dict)
    return {"data": post_dict}

# ── GET ONE POST ───────────────────────────────────────────────────────────────
@app.get("/posts/{id}")
def get_post(id: int):
    post = find_post(id)
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} was not found"
        )
    return {"data": post}

# ── DELETE A POST ──────────────────────────────────────────────────────────────
@app.delete("/posts/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int):
    index = find_index_post(id)
    if index is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    my_posts.pop(index)
    # Important: don't return anything for 204 responses
    # FastAPI will error if you try to return data with a 204 status

# ── UPDATE A POST ──────────────────────────────────────────────────────────────
@app.put("/posts/{id}")
def update_post(id: int, post: Post):
    index = find_index_post(id)
    if index is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    post_dict = post.dict()
    post_dict["id"] = id        # preserve the original ID
    my_posts[index] = post_dict  # replace the old post with the updated one
    return {"data": post_dict}
```

A few things worth noting here:

The `find_post` and `find_index_post` helper functions are just plain Python. The instructor acknowledges these aren't the most efficient way to search a list, but it doesn't matter — we're replacing all of this with database queries soon.

For the delete route, you'll notice there's no `return` statement. This is intentional. HTTP 204 means "success, no content" — if you try to return data with a 204 status code, FastAPI will throw an error because 204 explicitly means the response body should be empty.

For the update route, we preserve the original ID (`post_dict["id"] = id`) because the client might not include the ID in their request body — and even if they do, we want to use the ID from the URL, not whatever they sent in the body.

---

## Moving Schemas to Their Own File

As your app grows, you'll have Pydantic models for posts, users, tokens, and more. Keeping all of them in `main.py` makes that file very long and hard to navigate.

Create a new file `app/schemas.py` and move all your Pydantic models there:

```python
# app/schemas.py
from pydantic import BaseModel
from typing import Optional

class PostBase(BaseModel):
    title: str
    content: str
    published: bool = True

class PostCreate(PostBase):
    pass   # inherits everything from PostBase, nothing extra needed for creation

class PostUpdate(PostBase):
    pass   # same fields for updating
```

Notice the inheritance pattern: `PostBase` contains all the shared fields. `PostCreate` and `PostUpdate` both inherit from it. This means if you add a new field to `PostBase`, both create and update automatically get it too — you only change one place.

In `main.py`, import and use them:

```python
from . import schemas  # the dot means "from this same package (app folder)"

@app.post("/posts")
def create_post(post: schemas.PostCreate):
    # ...
```

---

## Response Models — Controlling What You Send Back

Just like you define what data the client must send you, you can define exactly what data you send back. This is called a **response model**.

Why does this matter? Imagine your database stores a user's hashed password. When you fetch a user and return them in an API response, you definitely don't want to accidentally include the password in the JSON. A response model lets you specify exactly which fields are included.

You set the response model on the decorator:

```python
class PostResponse(BaseModel):
    id: int
    title: str
    content: str
    published: bool
    
    class Config:
        orm_mode = True   # we'll explain this when we get to databases

@app.get("/posts/{id}", response_model=PostResponse)
def get_post(id: int):
    # even if the post object has extra fields, only id/title/content/published are returned
    ...
```

The `class Config: orm_mode = True` line is needed later when we return SQLAlchemy database objects. Without it, Pydantic doesn't know how to read attributes from SQLAlchemy model instances. We'll come back to this.

For a list of posts, wrap the type in `List`:

```python
from typing import List

@app.get("/posts", response_model=List[PostResponse])
def get_posts():
    ...
```
