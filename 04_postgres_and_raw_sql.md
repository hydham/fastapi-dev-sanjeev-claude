# Chapter 4: PostgreSQL and Raw SQL — Understanding Your Database

## What Is a Database and Why Do We Need One?

Up until now, our posts lived in a Python list in memory. The moment you restart your FastAPI server, everything is gone. That's obviously not how any real application works. When you post something on Twitter, it doesn't disappear when Twitter restarts their servers.

A **database** is a collection of organized data stored on disk — meaning it persists even when applications restart, servers reboot, or the power goes out. Every application you've ever used stores its important data in a database somewhere.

When your FastAPI application wants to read or write data, it doesn't talk to the database directly. Instead, it talks to a **Database Management System (DBMS)** — software that sits between your app and the actual data, handling queries, ensuring data integrity, managing multiple simultaneous connections, and much more. Think of the DBMS as a very smart librarian: your app asks for a book (data), the librarian fetches it and hands it over.

---

## Relational vs NoSQL Databases

There are two main branches of databases. This course focuses entirely on **relational databases** (also called SQL databases):

**Relational databases** organize data into tables with rows and columns — just like spreadsheets. They use **SQL** (Structured Query Language) to interact with data. Examples: PostgreSQL, MySQL, SQLite, SQL Server, Oracle.

**NoSQL databases** store data differently — as documents, key-value pairs, graphs, etc. They don't use SQL. Examples: MongoDB, Redis, Cassandra.

This course uses **PostgreSQL**. The instructor makes an important point: once you understand one SQL database, switching to another is mostly learning minor differences. 95% of what you learn here applies to MySQL, SQLite, and others.

---

## Tables, Columns, and Rows

A database table represents one subject in your application. Think of each table as a spreadsheet:

- An **e-commerce app** would have tables for `users`, `products`, `orders`, `reviews`
- A **social media app** would have tables for `users`, `posts`, `votes`

Each table has **columns** — the attributes or properties of that subject:
- A `users` table might have columns: `id`, `email`, `password`, `created_at`
- A `posts` table might have columns: `id`, `title`, `content`, `published`, `created_at`, `owner_id`

Each **row** is one individual entry. One row in `users` = one user account.

---

## Data Types in PostgreSQL

Just like Python has `str`, `int`, `bool`, etc., PostgreSQL has data types for each column. When you create a column, you must specify what kind of data it holds:

**Text types:**
- `VARCHAR` (or `CHARACTER VARYING`) — variable-length text with an optional max length. Use for names, emails, titles.
- `TEXT` — unlimited length text. Good for long content.

**Numeric types:**
- `INTEGER` (or `INT`) — whole numbers, roughly ±2 billion max. Good for IDs, counts.
- `BIGINT` — much larger whole numbers, for when you might exceed 2 billion.
- `SMALLINT` — smaller range, uses less storage.
- `NUMERIC` / `DECIMAL` — exact decimal numbers. Good for prices.
- `FLOAT` — approximate decimal numbers.

**Other types:**
- `BOOLEAN` — `true` or `false`.
- `TIMESTAMP WITH TIME ZONE` — date and time. Good for `created_at` fields.
- `SERIAL` — special integer type that **auto-increments**. Every new row automatically gets the next number (1, 2, 3...). Perfect for ID columns.

---

## Primary Keys

Every table needs a way to uniquely identify each row. That's what a **primary key** is: a column (or group of columns) where every value is unique — no two rows can have the same value.

Rules for primary keys:
- Must be unique across all rows
- Cannot be `NULL` (empty)
- Each table can have only one primary key (though it can span multiple columns — more on this in Chapter 9)

The most common pattern is having an `id` column of type `SERIAL` as the primary key. The database generates the IDs automatically, and since they auto-increment, they're always unique.

```sql
id SERIAL PRIMARY KEY
```

But the ID column isn't the only valid choice. An email column works as a primary key if you can guarantee every email is unique. A phone number, a social security number — anything that's guaranteed unique per row can be a primary key.

---

## Constraints

**Constraints** are extra rules you can attach to columns:

**NOT NULL** — this column must always have a value. If you try to create a row without providing this column, PostgreSQL throws an error.

```sql
name VARCHAR NOT NULL
```

**UNIQUE** — every value in this column must be different. Good for email addresses — you don't want two users with the same email.

```sql
email VARCHAR UNIQUE NOT NULL
```

**DEFAULT** — if a value isn't provided, use this default. Good for things like `published` (default to true) or `created_at` (default to the current timestamp).

```sql
published BOOLEAN DEFAULT TRUE
created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
```

`NOW()` is a PostgreSQL function that returns the current date and time. Setting it as the default means PostgreSQL automatically fills in the timestamp whenever a row is inserted.

---

## Installing PostgreSQL

**On Windows:**
1. Search for "postgresql" and go to postgresql.org
2. Click Downloads → Windows → Download the Installer
3. Download the latest version (13.x or higher)
4. Run the installer — leave the default installation directory
5. Select all components (PostgreSQL Server, pgAdmin 4, Stack Builder, Command Line Tools)
6. **Remember the password you set** for the default `postgres` user — you'll need it
7. Leave the default port as **5432** (this is the standard PostgreSQL port)
8. Finish the installation

**On Mac:**
1. Search for "postgresql" and go to postgresql.org
2. Click Downloads → Mac → Download the Installer
3. Download and run the latest version installer
4. Follow the same steps as Windows
5. You can uncheck Stack Builder (we won't use it)
6. **Remember the password** for the `postgres` user

---

## pgAdmin — The GUI for PostgreSQL

**pgAdmin** is a graphical interface for managing your PostgreSQL databases. Think of it as a control panel where you can create databases, create tables, run queries, and view your data — all without typing SQL commands.

When you first open pgAdmin, it asks for a **master password**. This is pgAdmin's own password (to protect the credentials it stores) — it's separate from your PostgreSQL password.

**Connecting to your local PostgreSQL:**

1. In the left panel under "Servers", you should see a server already listed. If not, right-click "Servers" → Create → Server
2. Give it a name: "Local PostgreSQL"
3. In the Connection tab:
   - Host: `localhost`
   - Port: `5432`
   - Database: `postgres`
   - Username: `postgres`
   - Password: whatever you set during installation
4. Click Save

Once connected, you'll see your server with a default database called `postgres` already inside it.

---

## Creating Your Application Database

Your PostgreSQL installation comes with a default database called `postgres`. You'll leave that alone and create a fresh one for your app.

In pgAdmin:
1. Right-click on "Databases" → Create → Database
2. Name it `fastapi` (or whatever you prefer)
3. Click the "SQL" tab to see the SQL that pgAdmin will run: `CREATE DATABASE fastapi;`
4. Click Save

You now have a fresh, empty database called `fastapi`.

---

## Creating Your First Table

In pgAdmin, expand your `fastapi` database → Schemas → public → Tables. Right-click Tables → Create → Table.

**General tab:** Name it `products` (we're practicing with a simple example before building the real posts table).

**Columns tab:** Click the + button to add columns:

| Column Name | Data Type | Not Null | Primary Key | Notes |
|------------|-----------|----------|-------------|-------|
| `id` | SERIAL | Yes | Yes | Auto-increments |
| `name` | CHARACTER VARYING | Yes | No | Product name |
| `price` | INTEGER | Yes | No | (simplified — real prices use NUMERIC) |
| `is_sale` | BOOLEAN | No | No | Default: false |
| `inventory` | INTEGER | No | No | Default: 0 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Yes | No | Default: NOW() |

For `is_sale`, add a default value of `false`. For `inventory`, add a default of `0`. For `created_at`, go to Constraints and set the default to `now`.

Click Save. Your `products` table now exists in PostgreSQL.

---

## SQL — The Language of Databases

SQL (Structured Query Language) is how you talk to a relational database. It's not a programming language like Python — it's a query language. You write SQL statements describing *what* you want, and the database figures out *how* to get it.

To run SQL in pgAdmin: right-click your database → Query Tool. A text editor opens where you type SQL. Click the play button (▶) to run it.

**Important:** Every SQL statement ends with a semicolon `;`.

**Capitalization:** SQL keywords like `SELECT`, `FROM`, `WHERE` are conventionally written in all caps. This isn't required — SQL is case-insensitive — but it makes your queries much easier to read by visually separating SQL keywords from your table/column names.

---

## SELECT — Reading Data

The most common SQL operation: getting data.

**Get everything from a table:**

```sql
SELECT * FROM products;
```

- `SELECT` — we want to retrieve data
- `*` — give me every column (the asterisk means "all")
- `FROM products` — from the table named `products`

**Get specific columns only:**

```sql
SELECT name, price FROM products;
```

Only returns the `name` and `price` columns, ignoring all others.

**Rename a column in the output:**

```sql
SELECT id AS product_id, name FROM products;
```

The column is still called `id` in the database — we're just renaming it in this query's output to `product_id`. Useful when your backend code expects a differently named field.

---

## WHERE — Filtering Results

Add conditions to filter which rows you get back:

```sql
SELECT * FROM products WHERE price = 200;
```

Only returns rows where the price is exactly 200.

```sql
SELECT * FROM products WHERE price > 50;
```

Returns rows where price is greater than 50.

**All comparison operators:**

```sql
WHERE price = 100       -- exactly equal
WHERE price != 100      -- not equal (also works as <>)
WHERE price > 100       -- greater than
WHERE price >= 100      -- greater than or equal
WHERE price < 100       -- less than
WHERE price <= 100      -- less than or equal
```

**String comparisons need single quotes:**

```sql
SELECT * FROM products WHERE name = 'TV';
```

Numbers don't need quotes. Text does. Always single quotes, not double quotes.

**Combining conditions:**

```sql
-- Both conditions must be true (AND)
SELECT * FROM products WHERE price > 20 AND inventory > 0;

-- At least one condition must be true (OR)
SELECT * FROM products WHERE price > 100 OR price < 20;
```

**The IN operator — cleaner alternative to multiple ORs:**

```sql
-- Instead of: WHERE id = 1 OR id = 2 OR id = 3
SELECT * FROM products WHERE id IN (1, 2, 3);
```

---

## LIKE — Pattern Matching on Text

When you need to search text that contains certain characters (like a search box):

```sql
-- Get all products whose name starts with "TV"
SELECT * FROM products WHERE name LIKE 'TV%';

-- The % is a wildcard meaning "any characters after this"

-- Get all products whose name ends with "r"
SELECT * FROM products WHERE name LIKE '%r';

-- Get all products whose name contains "en" anywhere
SELECT * FROM products WHERE name LIKE '%en%';

-- Get everything that does NOT contain "en"
SELECT * FROM products WHERE name NOT LIKE '%en%';
```

`%` means "zero or more of any characters". It's similar to `*` in file system searches.

---

## ORDER BY — Sorting Results

```sql
-- Sort by price, lowest first (ascending is default)
SELECT * FROM products ORDER BY price;

-- Same thing, explicit ascending
SELECT * FROM products ORDER BY price ASC;

-- Sort by price, highest first
SELECT * FROM products ORDER BY price DESC;

-- Sort by inventory, then by price as a tiebreaker
SELECT * FROM products ORDER BY inventory DESC, price ASC;

-- Sort by most recently created (latest first)
SELECT * FROM products ORDER BY created_at DESC;
```

---

## LIMIT and OFFSET — Pagination

In real applications with millions of rows, you never return everything at once. You use LIMIT to cap the number of results:

```sql
-- Only return the first 10 products
SELECT * FROM products LIMIT 10;

-- Skip the first 20 products, then return the next 10
-- (This is page 3 if you have 10 per page)
SELECT * FROM products LIMIT 10 OFFSET 20;
```

`OFFSET` skips rows before starting to collect results. This is how pagination works in your API: page 1 is `LIMIT 10 OFFSET 0`, page 2 is `LIMIT 10 OFFSET 10`, page 3 is `LIMIT 10 OFFSET 20`.

---

## INSERT — Adding New Rows

```sql
INSERT INTO products (name, price, inventory)
VALUES ('Tortilla', 4, 1000);
```

Breakdown:
- `INSERT INTO products` — which table to insert into
- `(name, price, inventory)` — which columns you're providing values for
- `VALUES ('Tortilla', 4, 1000)` — the actual values, matching the column order above

Columns not listed (like `is_sale` and `created_at`) will use their defaults.

**Insert multiple rows at once:**

```sql
INSERT INTO products (name, price, inventory)
VALUES 
    ('Laptop', 999, 50),
    ('Monitor', 399, 25),
    ('Keyboard', 79, 100);
```

**Get the inserted row back (very useful for APIs):**

```sql
INSERT INTO products (name, price, inventory)
VALUES ('Car', 50000, 3)
RETURNING *;
```

`RETURNING *` makes PostgreSQL send back the newly created row, including the auto-generated `id` and `created_at`. This is how your API can tell the client "here's the post you just created, including its new ID."

You can return specific columns too: `RETURNING id, created_at`

---

## UPDATE — Modifying Existing Rows

```sql
UPDATE products
SET name = 'Flour Tortilla', price = 5
WHERE id = 25;
```

Breakdown:
- `UPDATE products` — which table to update
- `SET name = 'Flour Tortilla', price = 5` — the columns to update and their new values
- `WHERE id = 25` — which rows to update (without WHERE, every row gets updated!)

**Always include a WHERE clause when updating** unless you genuinely want to update every single row.

**Get the updated row back:**

```sql
UPDATE products
SET is_sale = true
WHERE id = 30
RETURNING *;
```

---

## DELETE — Removing Rows

```sql
DELETE FROM products WHERE id = 10;
```

**Get the deleted row back before it's gone:**

```sql
DELETE FROM products WHERE id = 11
RETURNING *;
```

**Delete multiple rows based on a condition:**

```sql
DELETE FROM products WHERE inventory = 0;
```

This deletes every product with zero inventory. Notice `RETURNING` would give you all deleted rows.

**Warning:** `DELETE FROM products;` (no WHERE clause) deletes everything in the table. Always double-check you have the right WHERE condition before running a DELETE.

---

## Setting Up the Posts Table for Our App

Now that we understand the concepts, let's create the actual table our API will use. In pgAdmin, right-click Tables → Create → Table:

**Name:** `posts`

**Columns:**

| Column Name | Data Type | Not Null | Primary Key | Default/Notes |
|------------|-----------|----------|-------------|---------------|
| `id` | SERIAL | Yes | Yes | Auto-increments |
| `title` | CHARACTER VARYING | Yes | No | |
| `content` | CHARACTER VARYING | Yes | No | |
| `published` | BOOLEAN | Yes | No | Default: `true` |
| `created_at` | TIMESTAMP WITH TIME ZONE | Yes | No | Default: `now` |

For `created_at`, go to Constraints in the column settings and set the default value to `now`.

Click Save. You now have a `posts` table ready for our app to use.

Add some test data through pgAdmin's "View/Edit Data" interface before moving on, so you have something to query when you connect FastAPI to the database.

---

## Connecting FastAPI to PostgreSQL with psycopg2

`psycopg2` is the Python library (called a "driver") that lets Python code talk to a PostgreSQL database. Install it:

```bash
pip install psycopg2-binary
```

The `-binary` version includes pre-compiled C code and doesn't require any additional build tools. Perfect for development.

Here's how to set up the connection in your `main.py`:

```python
import psycopg2
from psycopg2.extras import RealDictCursor
import time

# We'll keep trying to connect until we succeed
while True:
    try:
        conn = psycopg2.connect(
            host="localhost",          # where the database is running
            database="fastapi",        # the name of our database
            user="postgres",           # the PostgreSQL username
            password="password123",    # the PostgreSQL password
            cursor_factory=RealDictCursor  # returns results as dicts instead of tuples
        )
        cursor = conn.cursor()         # the cursor is what we use to execute SQL
        print("Database connection was successful!")
        break   # exit the while loop — we're connected
    except Exception as error:
        print("Connecting to database failed")
        print("Error:", error)
        time.sleep(2)   # wait 2 seconds before trying again
```

**Why the while loop?** In production (and sometimes in development), the database might not be ready immediately when your app starts. This loop keeps retrying every 2 seconds until it connects successfully. This is especially important with Docker, where the database container might start slightly after the app container.

**`RealDictCursor`** is crucial. Without it, psycopg2 returns rows as Python tuples: `('TV', 200, 5)`. You'd have to remember which index corresponds to which column. With `RealDictCursor`, rows come back as Python dictionaries: `{'name': 'TV', 'price': 200, 'inventory': 5}`. Much more usable.

**`conn`** is the connection object — your live connection to the database.

**`cursor`** is what you actually use to send SQL. Think of the connection as the phone line and the cursor as the person talking on it.

---

## Running Queries with psycopg2

With the connection and cursor set up, running queries is straightforward:

```python
@app.get("/posts")
def get_posts():
    cursor.execute("""SELECT * FROM posts""")
    posts = cursor.fetchall()   # fetchall() gets every result row
    return {"data": posts}
```

For queries that might match just one row (like getting a post by ID), use `fetchone()`:

```python
@app.get("/posts/{id}")
def get_post(id: int):
    cursor.execute("""SELECT * FROM posts WHERE id = %s""", (str(id),))
    post = cursor.fetchone()
    
    if not post:
        raise HTTPException(status_code=404, detail=f"Post with id {id} was not found")
    
    return {"data": post}
```

**Critical security note:** Never do this:

```python
# DANGEROUS — vulnerable to SQL injection!
cursor.execute(f"SELECT * FROM posts WHERE id = {id}")
```

Always use `%s` placeholders and pass the values as a separate tuple. This is called **parameterized queries** (or **prepared statements**), and psycopg2 automatically sanitizes the values to prevent SQL injection attacks. SQL injection is where a malicious user puts SQL code into input fields to manipulate your database — parameterized queries prevent this.

---

## Committing Changes

For SELECT queries, you just execute and fetch. But for INSERT, UPDATE, and DELETE, you need one extra step — **committing** the changes:

```python
@app.post("/posts", status_code=201)
def create_post(post: schemas.PostCreate):
    cursor.execute(
        """INSERT INTO posts (title, content, published) VALUES (%s, %s, %s) RETURNING *""",
        (post.title, post.content, post.published)
    )
    new_post = cursor.fetchone()   # get the newly created post (because of RETURNING *)
    conn.commit()                  # ← this actually saves the change to the database!
    return {"data": new_post}
```

Without `conn.commit()`, your INSERT runs but the changes are "staged" — they look like they worked but they're not actually saved. The database is waiting for you to confirm. Calling `conn.commit()` finalizes the operation.

Think of it like writing a text message — you've typed it, but until you hit Send, it hasn't actually been sent.
