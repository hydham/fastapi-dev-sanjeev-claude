# Chapter 3: Building CRUD — From In-Memory Storage to Real Patterns

## Why Start Without a Database?

The instructor makes a deliberate choice here: before connecting to PostgreSQL, we build the entire CRUD API using just a Python list to store data. Every time you restart the server the data disappears — so it's obviously not a real solution. But this approach lets you understand routing, request handling, response shaping, and validation without the added complexity of SQL and database connections all at once.

Think of it as learning to ride a bicycle with training wheels. Once the concepts click, you remove the training wheels (the in-memory list) and replace them with a real database. The routes themselves barely change.

---

## The Data Structure We're Working With

Our in-memory "database" is just a Python list of dictionaries:

```python
my_posts = [
    {"title": "Title of Post 1", "content": "Content of Post 1", "id": 1},
    {"title": "Favorite Foods", "content": "Pizza and Burgers", "id": 2}
]
```

Each dictionary represents one post. The `id` field is what lets us look up, update, or delete a specific post. In a real database, the database generates IDs automatically — for now we generate random numbers ourselves.

---

## Get All Posts

This is the simplest route — just return everything in the list:

```python
@app.get("/posts")
def get_posts():
    return {"data": my_posts}
```

Test it in Postman: GET request to `http://127.0.0.1:8000/posts`. You'll see both posts returned as JSON. FastAPI automatically serializes Python lists and dictionaries to JSON.

---

## Create a Post

When a client wants to create a new post, they send a POST request with the post data in the body. We validate it with Pydantic, generate a random ID, append it to our list, and send the new post back:

```python
from pydantic import BaseModel
from typing import Optional
import random

class Post(BaseModel):
    title: str
    content: str
    published: bool = True
    rating: Optional[int] = None

@app.post("/posts", status_code=201)
def create_post(post: Post):
    post_dict = post.dict()           # convert Pydantic model to Python dict
    post_dict["id"] = random.randrange(0, 10000000)  # generate a fake ID
    my_posts.append(post_dict)        # add to our list
    return {"data": post_dict}        # send the new post back (including its new ID)
```

Why do we return `post_dict` instead of just `post`? Because `post_dict` now has the `id` field we added. The original `post` Pydantic object doesn't have an `id` — that's not part of the schema the client sends.

Why status code 201? Because HTTP convention says you use 201 (Created) when something is successfully created, as opposed to 200 (OK) which means "success" generically. The client's frontend code can check for 201 to know a resource was created.

---

## Get One Post by ID

To get a specific post, the client puts the post's ID in the URL: `/posts/42`. FastAPI extracts that `42` as a path parameter.

```python
def find_post(id):
    """Search through my_posts and return the post that has the matching id"""
    for p in my_posts:
        if p["id"] == id:
            return p
    # if we loop through everything and find nothing, Python implicitly returns None

@app.get("/posts/{id}")
def get_post(id: int):
    post = find_post(id)
    
    if not post:   # if find_post returned None, the post doesn't exist
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} was not found"
        )
    
    return {"data": post}
```

Notice `id: int` in the function signature. This tells FastAPI two things: extract the `{id}` from the URL, and make sure it's convertible to an integer. If someone requests `/posts/hello`, FastAPI automatically rejects it with a 422 error before your code even runs.

The `find_post` helper loops through `my_posts` looking for a post whose `id` matches what was requested. If none found, it returns `None`, and our `if not post` check catches that.

---

## The 404 Pattern

The 404 pattern appears constantly in CRUD APIs. Whenever you're operating on a specific resource (one post, one user) by ID:

1. Look it up
2. If not found → raise 404
3. If found → proceed with the operation

This pattern is so common that once you see it a few times it becomes automatic. Every "get by ID", "update by ID", and "delete by ID" route uses it.

The reason we send 404 (Not Found) and not just a 200 with `null` data is that the HTTP status code is how clients understand what happened. A 404 tells the frontend "this thing doesn't exist" — the frontend can then show the user a "Post not found" message without having to parse the response body to figure out what went wrong.

---

## Delete a Post

Deleting requires finding the post's position in the list (its index) so we can remove it:

```python
def find_index_post(id):
    """Returns the INDEX (position number) of the post in my_posts that has matching id"""
    for i, p in enumerate(my_posts):
        # enumerate() gives us both the index (i) and the item (p) as we loop
        if p["id"] == id:
            return i
    # returns None if not found

@app.delete("/posts/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int):
    index = find_index_post(id)
    
    if index is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    my_posts.pop(index)  # remove the item at that position from the list
    # DO NOT return anything here — 204 means "success, no content"
```

Two important things:

**`enumerate()`** is a built-in Python function that gives you both the index and the item as you loop. Without it, you'd only get the item and you'd have to track the index manually. `for i, p in enumerate(my_posts)` gives you `i` (0, 1, 2...) and `p` (the actual dictionary) simultaneously.

**204 No Content** — HTTP convention says when you successfully delete something, you return status 204 with an empty body. FastAPI enforces this — if you try to return data with a 204 status, it will throw an error. Just don't return anything from the delete route and you're fine.

---

## Update a Post

Updating replaces the entire post at a given ID with new data from the request:

```python
@app.put("/posts/{id}")
def update_post(id: int, post: Post):
    index = find_index_post(id)
    
    if index is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    post_dict = post.dict()    # convert incoming Pydantic model to dict
    post_dict["id"] = id       # preserve the original ID (don't let it get lost)
    my_posts[index] = post_dict  # replace old post with updated one
    
    return {"data": post_dict}
```

Why do we set `post_dict["id"] = id`? Because the client sends just the updated content — title, content, published status. They don't send the ID in the body (it's in the URL). If we didn't manually add the ID back, the updated post dictionary would be missing its ID field.

Why PUT and not PATCH? PUT means "replace everything." The client must send all fields. PATCH means "update only the fields I'm sending." For simplicity, this course uses PUT throughout.

---

## A Complete Test Sequence in Postman

Here's how you'd manually test all the CRUD operations to make sure they work:

1. **Create** — POST to `/posts` with body `{"title": "Test Post", "content": "Hello"}` → should get 201 back with an ID
2. **Read All** — GET to `/posts` → should see your new post in the list
3. **Read One** — GET to `/posts/{id}` using the ID from step 1 → should get that specific post
4. **Update** — PUT to `/posts/{id}` with body `{"title": "Updated Title", "content": "Updated content"}` → should get the updated post back
5. **Delete** — DELETE to `/posts/{id}` → should get 204 with no body
6. **Verify Delete** — GET to `/posts/{id}` with the deleted ID → should get 404

If all six steps work as described, your CRUD API is functioning correctly.

---

## Organizing Routes with Routers

As your API grows, keeping all your routes in one giant `main.py` file becomes unmanageable. When you add user routes, authentication routes, vote routes — a single file could have 50+ functions.

FastAPI has a solution: **APIRouter**. It lets you group related routes into separate files, then register them all in `main.py`.

Create a `routers` folder inside `app`:

```
app/
├── routers/
│   ├── __init__.py    ← makes this a Python package
│   ├── post.py        ← all post-related routes
│   └── user.py        ← all user-related routes
├── __init__.py
├── main.py
└── schemas.py
```

In `app/routers/post.py`:

```python
from fastapi import APIRouter, HTTPException, status

# Create a router — think of it as a mini FastAPI app
router = APIRouter(
    prefix="/posts",   # every route in this file automatically starts with /posts
    tags=["Posts"]     # groups these routes under "Posts" in the auto-documentation
)

# Notice: we use router.get, router.post, etc. — NOT app.get, app.post
# Also notice: the URL is just "/" not "/posts/" because the prefix handles that
@router.get("/")
def get_posts():
    return {"data": my_posts}

@router.post("/", status_code=status.HTTP_201_CREATED)
def create_post(post: schemas.PostCreate):
    ...

@router.get("/{id}")
def get_post(id: int):
    ...

@router.delete("/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int):
    ...

@router.put("/{id}")
def update_post(id: int, post: schemas.PostCreate):
    ...
```

The `prefix="/posts"` on the router means every route in this file automatically gets `/posts` prepended. So `"/"` becomes `/posts/` and `"/{id}"` becomes `/posts/{id}`. You don't have to repeat `/posts` on every single route decorator.

The `tags=["Posts"]` groups all these routes together under a "Posts" section in the `/docs` documentation page.

In `main.py`, import and register the router:

```python
from fastapi import FastAPI
from .routers import post, user

app = FastAPI()

app.include_router(post.router)   # registers all routes from post.py
app.include_router(user.router)   # registers all routes from user.py
```

`include_router` basically says "take all the routes defined in that router and add them to this app." The behavior is identical to having defined them directly in `main.py` — the only difference is organization.

---

## Postman Environments and Variables

As your Postman collection grows, you'll notice you're typing `http://127.0.0.1:8000` over and over in every request URL. When you eventually deploy your app to a real server with a different IP address, you'd have to update every single request.

**Environments** in Postman solve this. An environment is a set of variables that apply to all your requests.

Create a new environment:
1. Click the **Environments** icon in Postman
2. Create a new environment called "Dev FastAPI"
3. Add a variable: **Key** = `URL`, **Value** = `http://127.0.0.1:8000`
4. Save

Now in any request URL, use the variable with double curly braces:

```
{{URL}}/posts
```

When you select the "Dev FastAPI" environment from the top-right dropdown, Postman replaces `{{URL}}` with `http://127.0.0.1:8000`. If you later create a "Production" environment with a real server URL, switching environments instantly updates all your requests.

---

## Automatically Setting the JWT Token

Once we add authentication (Chapter 8), every protected request needs an Authorization header with a Bearer token. You'd have to log in, copy the token, and paste it into every single request manually — which is tedious.

Postman's **Tests** tab lets you run JavaScript after a request completes. In your Login request, add this to the Tests tab:

```javascript
pm.environment.set("jwt", pm.response.json().access_token)
```

This automatically saves the access token from the login response into an environment variable called `jwt`. Now in any authenticated request, set the Authorization to **Bearer Token** and use `{{jwt}}` as the token value. Every time you log in, all your other requests automatically get the fresh token.
