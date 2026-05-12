# Chapter 5: Connecting PostgreSQL to FastAPI — Full CRUD with a Real Database

## Replacing In-Memory Storage with a Real Database

Up until now, our data lived in a Python list called `my_posts`. When the server restarted, everything was gone. Now we're connecting to PostgreSQL, and our data will actually persist.

The shape of our routes doesn't change at all — the URLs, the HTTP methods, the status codes, the Pydantic schemas. What changes is the code *inside* each route function: instead of manipulating a Python list, we're now executing SQL queries against a real database.

This chapter assumes you've already installed psycopg2, set up the connection in `main.py` as shown in Chapter 4, and created the `posts` table in PostgreSQL.

---

## The Full CRUD Implementation with Raw SQL

Here's the complete rewrite of all five CRUD operations using psycopg2. Read through each one carefully — every line is explained.

### Get All Posts

```python
@app.get("/posts")
def get_posts():
    cursor.execute("""SELECT * FROM posts""")
    # fetchall() runs the query and returns every matching row as a list of dicts
    posts = cursor.fetchall()
    return {"data": posts}
```

Nothing complicated here. We execute the SQL, fetch every result, and return it. FastAPI converts the list of dictionaries to JSON automatically.

### Get One Post by ID

```python
@app.get("/posts/{id}")
def get_post(id: int):
    # %s is a placeholder for the actual value — always use this, never f-strings
    # The trailing comma after str(id) is important — it makes Python treat this as a tuple
    cursor.execute("""SELECT * FROM posts WHERE id = %s""", (str(id),))
    post = cursor.fetchone()  # fetchone() stops after the first match — more efficient
    
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} was not found"
        )
    
    return {"data": post}
```

Why `str(id)` even though we validated `id` as an integer? The psycopg2 library requires the values in the tuple to match certain expectations. The `%s` syntax expects you to pass a string representation. If you pass the integer directly, you may get an error saying "int object does not support indexing." Just wrap it in `str()` to be safe.

Why `fetchone()` instead of `fetchall()`? Because there's only ever one post with a given ID (it's a primary key — guaranteed unique). Using `fetchall()` would make PostgreSQL scan the entire table even after finding the match. `fetchone()` stops immediately after the first result, which is more efficient.

### Create a Post

```python
@app.post("/posts", status_code=status.HTTP_201_CREATED)
def create_post(post: schemas.PostCreate):
    # We use RETURNING * so PostgreSQL sends back the newly created row
    # This gives us the auto-generated id and created_at timestamp
    cursor.execute(
        """INSERT INTO posts (title, content, published) VALUES (%s, %s, %s) RETURNING *""",
        (post.title, post.content, post.published)
    )
    new_post = cursor.fetchone()  # get the row that RETURNING * gave us
    conn.commit()                 # CRITICAL: save changes to the database
    
    return {"data": new_post}
```

The `RETURNING *` at the end of the SQL is what lets us send the newly created post back to the client — including the ID that PostgreSQL generated for us. Without `RETURNING *`, we'd execute the INSERT successfully but not know what ID was assigned.

`conn.commit()` is critical. Without it, the INSERT runs but doesn't get permanently saved. It's like typing a document but not hitting Save.

### Delete a Post

```python
@app.delete("/posts/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(id: int):
    cursor.execute(
        """DELETE FROM posts WHERE id = %s RETURNING *""",
        (str(id),)
    )
    deleted_post = cursor.fetchone()  # get the deleted row
    
    if deleted_post is None:  # if nothing was deleted, the post didn't exist
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    conn.commit()  # commit the deletion
    # Return nothing — 204 means "success, no content"
```

`RETURNING *` on a DELETE works the same way as on INSERT — it sends back the row before it gets deleted. If `fetchone()` returns `None`, it means no rows were deleted, which means no post with that ID existed.

### Update a Post

```python
@app.put("/posts/{id}")
def update_post(id: int, post: schemas.PostCreate):
    cursor.execute(
        """UPDATE posts SET title = %s, content = %s, published = %s 
           WHERE id = %s RETURNING *""",
        (post.title, post.content, post.published, str(id))
    )
    updated_post = cursor.fetchone()
    
    if updated_post is None:  # no rows updated means the post didn't exist
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {id} does not exist"
        )
    
    conn.commit()
    return {"data": updated_post}
```

Notice the WHERE clause: `WHERE id = %s`. Without it, you'd update every single post in the database. Always include the WHERE clause for UPDATE operations unless you genuinely want to update everything.

The `SET` clause lists each column you want to update with its new value. The order of placeholders in the VALUES tuple must match the order of the `%s` placeholders in the SQL.

---

## Testing the Complete Flow

With all five routes implemented, test in Postman:

1. **Create**: POST to `{{URL}}/posts` with `{"title": "My First Real Post", "content": "Stored in PostgreSQL!"}` → You should get a 201 back with an `id` and `created_at` that PostgreSQL generated
2. **Read All**: GET to `{{URL}}/posts` → Should show your post
3. **Read One**: GET to `{{URL}}/posts/{id}` using the ID from step 1
4. **Update**: PUT to `{{URL}}/posts/{id}` with `{"title": "Updated Title", "content": "Updated content"}`
5. **Delete**: DELETE to `{{URL}}/posts/{id}` → Should get 204 back
6. **Verify Persistence**: Stop your server (Ctrl+C), restart it, GET all posts → Your posts still exist

That last step is the key difference from in-memory storage. Your data survives server restarts now.

---

## The Hard-Coded Credentials Problem

Look at the database connection code we wrote:

```python
conn = psycopg2.connect(
    host="localhost",
    database="fastapi",
    user="postgres",
    password="password123",   # ← this is in your code!
    ...
)
```

This is **terrible practice** for two reasons:

1. **Security**: Your database password is sitting in your code. If you push this to GitHub — even a private repository — your password is now in version control history forever. Anyone with access to the repo can see it.

2. **Environment differences**: Your development database is on `localhost`. Your production database will be on some cloud server with a different hostname, different credentials, probably a different database name. If you hardcode these values, you'd have to manually change your code every time you deploy.

The solution is **environment variables** — a way to configure your app differently based on where it's running. We cover this properly in Chapter 8 when we set up configuration management with Pydantic Settings. For now, acknowledge it's a problem and we'll fix it soon.

---

## What We've Learned — And What's Coming

With psycopg2 and raw SQL, you've seen that connecting to a database isn't magic. You execute strings of SQL, get back Python dictionaries, commit your changes. It's very direct and transparent — you know exactly what SQL is running.

This approach works great and many professional developers prefer raw SQL for its clarity and control. But there are trade-offs:

- You're writing SQL as strings — no syntax highlighting, no auto-complete in your editor
- You have to manually build SQL queries — more error-prone as complexity grows
- Creating tables requires either going through pgAdmin manually or writing `CREATE TABLE` SQL

The next chapter introduces **SQLAlchemy**, an ORM (Object Relational Mapper) that addresses these issues by letting you work with your database using Python classes and methods instead of raw SQL strings. Both approaches are valid — knowing both makes you a stronger developer.
