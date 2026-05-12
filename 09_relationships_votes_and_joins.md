# Chapter 9: Relationships, Foreign Keys, Votes, and SQL Joins

## One-to-Many Relationships

Now that we have both a `users` table and a `posts` table, we need to express the relationship between them. One user can create many posts, but each post belongs to exactly one user. This is called a **one-to-many relationship**.

The way relational databases express this relationship is through a **foreign key** — a column in one table that references the primary key of another table.

In our case, the `posts` table has an `owner_id` column that stores the `id` of the user who created that post:

```
users table:
| id | email             |
|----|-------------------|
| 21 | alice@example.com |
| 23 | bob@example.com   |

posts table:
| id | title         | owner_id |
|----|---------------|----------|
|  1 | First Post    |       21 |   ← created by Alice (id=21)
|  2 | Second Post   |       23 |   ← created by Bob (id=23)
|  3 | Third Post    |       21 |   ← created by Alice (id=21)
```

Now we can answer "who created post 2?" by looking up user with `id = 23`.

---

## Foreign Keys in PostgreSQL

When you set up a foreign key, PostgreSQL enforces two important rules:

1. **Referential integrity**: You cannot create a post with an `owner_id` that doesn't exist in the `users` table. If you try, PostgreSQL throws an error.

2. **Cascade behavior**: When the parent record (the user) is deleted, you decide what happens to the child records (their posts). Options:
   - `CASCADE` — automatically delete all the user's posts when the user is deleted
   - `SET NULL` — set `owner_id` to NULL when the user is deleted (requires column to be nullable)
   - `RESTRICT` — prevent deletion of the user if they have any posts

In SQL, creating a foreign key looks like:

```sql
-- In a CREATE TABLE or ALTER TABLE:
owner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE
```

---

## Foreign Keys in SQLAlchemy

In `models.py`, the Post model already has this (added in Chapter 8):

```python
from sqlalchemy import Column, Integer, String, Boolean, ForeignKey
from sqlalchemy.orm import relationship

class Post(Base):
    __tablename__ = "posts"
    
    id = Column(Integer, primary_key=True, nullable=False)
    title = Column(String, nullable=False)
    content = Column(String, nullable=False)
    published = Column(Boolean, server_default='TRUE', nullable=False)
    created_at = Column(TIMESTAMP(timezone=True), nullable=False, server_default=text('now()'))
    
    owner_id = Column(
        Integer,
        ForeignKey("users.id", ondelete="CASCADE"),
        # "users.id" = table_name.column_name — must match exactly
        nullable=False
    )
    
    # This is NOT a database column — it's SQLAlchemy magic
    # It tells SQLAlchemy: "when I load a Post, also load the related User"
    # After querying, post.owner gives you the full User object
    owner = relationship("User")
```

The `relationship("User")` line is what makes `post.owner` work. SQLAlchemy automatically runs an additional query to fetch the associated user. From a Python perspective, you can just write `post.owner.email` and it just works.

---

## What Cascade Deletion Looks Like

Let's say user `id=21` (Alice) has created 5 posts. When you delete Alice from the users table:

```sql
DELETE FROM users WHERE id = 21;
```

Because of `ON DELETE CASCADE`, PostgreSQL automatically deletes all 5 of Alice's posts too. This happens inside the database — you don't need any Python code for it.

If you had used `ON DELETE SET NULL` instead, Alice's posts would remain but their `owner_id` would be set to NULL. If you had used `RESTRICT`, the DELETE would fail until you manually deleted or reassigned Alice's posts first.

---

## Building the Voting / Likes System

Most social platforms let users like or upvote content. Let's build this.

**Requirements:**
- A user should be able to like a post
- A user can only like a post once (no cheating the count)
- A user can unlike a post (remove their like)
- When we retrieve posts, include the total like count

---

## The Votes Table Design

We need a new table to track votes. Think about what data we need per vote:
- Which post was liked? → `post_id`
- Who liked it? → `user_id`

That's it. Two columns. But here's the key constraint: **the same user cannot vote on the same post twice**. We enforce this with a **composite primary key** — a primary key that spans both columns.

A composite primary key ensures the combination of `(post_id, user_id)` is unique. Individual values can repeat:
- User 21 can vote on post 5 AND post 10 (user_id=21 repeats, but the combinations are different)
- Post 5 can receive votes from user 21 AND user 23 (post_id=5 repeats, but the combinations are different)
- User 21 cannot vote on post 5 twice (that combination would be a duplicate — rejected)

In SQL (for understanding):

```sql
CREATE TABLE votes (
    post_id INTEGER NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, user_id)   -- composite primary key!
);
```

---

## The Vote Model in SQLAlchemy

Add to `models.py`:

```python
class Vote(Base):
    __tablename__ = "votes"
    
    post_id = Column(
        Integer,
        ForeignKey("posts.id", ondelete="CASCADE"),
        primary_key=True   # part of the composite primary key
    )
    user_id = Column(
        Integer,
        ForeignKey("users.id", ondelete="CASCADE"),
        primary_key=True   # part of the composite primary key
    )
```

When both columns have `primary_key=True`, SQLAlchemy creates a composite primary key spanning both. This enforces that `(post_id, user_id)` combinations must be unique.

---

## The Vote Route

Create `app/routers/vote.py`:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from .. import models, schemas, oauth2, database

router = APIRouter(
    prefix="/vote",
    tags=["Vote"]
)

@router.post("/", status_code=status.HTTP_201_CREATED)
def vote(
    vote: schemas.Vote,           # schema defines post_id and direction
    db: Session = Depends(database.get_db),
    current_user = Depends(oauth2.get_current_user)  # must be logged in
):
    # Step 1: Check the post exists
    post = db.query(models.Post).filter(models.Post.id == vote.post_id).first()
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Post with id {vote.post_id} does not exist"
        )
    
    # Step 2: Check if this user has already voted on this post
    vote_query = db.query(models.Vote).filter(
        models.Vote.post_id == vote.post_id,
        models.Vote.user_id == current_user.id
    )
    found_vote = vote_query.first()
    
    # Step 3: Direction 1 = add a like, Direction 0 = remove a like
    if vote.direction == 1:
        # User wants to add a vote
        if found_vote:
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail=f"User {current_user.id} has already voted on post {vote.post_id}"
            )
        new_vote = models.Vote(post_id=vote.post_id, user_id=current_user.id)
        db.add(new_vote)
        db.commit()
        return {"message": "Successfully added vote"}
    
    else:
        # User wants to remove their vote (direction = 0)
        if not found_vote:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail="Vote does not exist"
            )
        vote_query.delete(synchronize_session=False)
        db.commit()
        return {"message": "Successfully deleted vote"}
```

Add the Vote schema to `schemas.py`:

```python
from pydantic import BaseModel, conint

class Vote(BaseModel):
    post_id: int
    direction: conint(le=1)   
    # conint(le=1) means: integer, less than or equal to 1
    # So valid values are: 0 or 1 (and any negative int, but that's fine for our logic)
    # 1 = add a vote, 0 = remove a vote
```

Register the router in `main.py`:

```python
from .routers import post, user, auth, vote

app.include_router(vote.router)
```

---

## Testing Votes

**Add a vote:**
- POST to `{{URL}}/vote`
- Authorization: Bearer Token with `{{jwt}}`
- Body (JSON): `{"post_id": 1, "direction": 1}`
- Should get 201 back

**Try voting again on the same post:**
- Same request again
- Should get 409 Conflict: "User X has already voted on post Y"

**Remove a vote:**
- POST to `{{URL}}/vote`
- Body: `{"post_id": 1, "direction": 0}`
- Should get 200 back: "Successfully deleted vote"

**Vote on a post that doesn't exist:**
- Body: `{"post_id": 999, "direction": 1}`
- Should get 404

---

## SQL Joins — Getting Data from Two Tables at Once

Now that we have votes, we want to include the vote count when returning posts. But votes are in a separate table from posts. To get both in one query, we use a **JOIN**.

A SQL JOIN combines rows from two tables based on a matching condition. The most common type is a `LEFT JOIN` (also called `LEFT OUTER JOIN`).

### Understanding LEFT JOIN

Think of it this way: you have a left table (posts) and a right table (votes). A LEFT JOIN says: "give me every row from the left table. For each row, find matching rows in the right table. If there's a match, attach that data. If there's no match, still include the left row but fill the right side with NULLs."

In practice: every post appears in the results. For posts with votes, the vote data appears next to the post. For posts with no votes, the vote columns appear as NULL.

### The SQL JOIN Query

```sql
-- Get all posts with their vote counts
SELECT posts.*, COUNT(votes.post_id) AS votes
FROM posts
LEFT JOIN votes ON posts.id = votes.post_id
GROUP BY posts.id;
```

Breaking this down:
- `FROM posts` — start with the posts table (left table)
- `LEFT JOIN votes` — join with the votes table (right table)
- `ON posts.id = votes.post_id` — the matching condition: join when posts.id equals votes.post_id
- `GROUP BY posts.id` — group all matching vote rows by post
- `COUNT(votes.post_id)` — count how many vote rows were found for each post

Why `COUNT(votes.post_id)` instead of `COUNT(*)`? Because `COUNT(*)`  counts NULL values as 1, which would make posts with zero votes appear to have 1 vote. `COUNT(votes.post_id)` only counts non-NULL values — posts with no votes in the votes table will have NULL for vote data, so the count is 0.

---

## The Join in SQLAlchemy

```python
from sqlalchemy import func

@router.get("/", response_model=List[schemas.PostVoteResponse])
def get_posts(
    db: Session = Depends(get_db),
    current_user = Depends(oauth2.get_current_user),
    limit: int = 10,
    skip: int = 0,
    search: Optional[str] = ""
):
    results = db.query(
        models.Post,                                    # select from posts table
        func.count(models.Vote.post_id).label("votes") # count votes, name it "votes"
    ).join(
        models.Vote,                                    # join with votes table
        models.Vote.post_id == models.Post.id,          # on this condition
        isouter=True                                    # LEFT OUTER JOIN (include posts with 0 votes)
    ).group_by(
        models.Post.id                                  # group by post so COUNT works correctly
    ).filter(
        models.Post.title.contains(search)
    ).limit(limit).offset(skip).all()
    
    return results
```

`isouter=True` is what makes this a LEFT (outer) JOIN. Without it, SQLAlchemy uses an INNER JOIN, which would exclude posts with zero votes.

`func.count(models.Vote.post_id).label("votes")` generates `COUNT(votes.post_id) AS votes` in SQL. The `.label("votes")` gives the calculated column a name.

---

## The Response Schema for Posts with Votes

When you do this join, the result structure is different from before. Each row comes back as a tuple: `(Post object, vote_count_integer)`.

SQLAlchemy represents this as a named tuple where you access `row.Post` and `row.votes`. Update your schema to match:

```python
class PostVoteResponse(BaseModel):
    Post: PostResponse    # capital P — must match what SQLAlchemy returns
    votes: int
    
    class Config:
        orm_mode = True
```

And the PostResponse must include the owner:

```python
class PostResponse(PostBase):
    id: int
    created_at: datetime
    owner_id: int
    owner: UserResponse
    
    class Config:
        orm_mode = True
```

Now when you call `GET /posts`, each post looks like:

```json
{
    "Post": {
        "id": 1,
        "title": "My Post",
        "content": "Content here",
        "published": true,
        "created_at": "2024-01-15T10:30:00Z",
        "owner_id": 21,
        "owner": {
            "id": 21,
            "email": "alice@example.com",
            "created_at": "2024-01-14T09:00:00Z"
        }
    },
    "votes": 3
}
```

---

## Applying the Same Join to Get One Post

The same join logic applies to the single post endpoint:

```python
@router.get("/{id}", response_model=schemas.PostVoteResponse)
def get_post(id: int, db: Session = Depends(get_db), current_user = Depends(oauth2.get_current_user)):
    result = db.query(
        models.Post,
        func.count(models.Vote.post_id).label("votes")
    ).join(
        models.Vote,
        models.Vote.post_id == models.Post.id,
        isouter=True
    ).group_by(
        models.Post.id
    ).filter(
        models.Post.id == id
    ).first()
    
    if not result:
        raise HTTPException(status_code=404, detail=f"Post with id {id} not found")
    
    return result
```

---

## A Quick Tour of SQL Joins for Understanding

When learning joins, it helps to understand what each type does:

**INNER JOIN** — returns only rows where there's a match in BOTH tables. Posts with no votes would be excluded.

**LEFT JOIN (LEFT OUTER JOIN)** — returns all rows from the left table, with matched right table data attached. If no match, right side is NULL. Our choice — ensures all posts appear even with zero votes.

**RIGHT JOIN** — opposite of LEFT JOIN. All rows from right table, left side NULL if no match.

**FULL OUTER JOIN** — returns all rows from both tables, NULLs on either side where there's no match.

For our use case (all posts, with vote counts), LEFT JOIN is correct because we always want all posts, even those with zero votes.

---

## Checking Your Work — What the Database Shows

If you want to verify what's happening, run this in pgAdmin's Query Tool:

```sql
-- Check your votes
SELECT * FROM votes;

-- Check posts with their vote counts
SELECT posts.id, posts.title, COUNT(votes.post_id) AS vote_count
FROM posts
LEFT JOIN votes ON posts.id = votes.post_id
GROUP BY posts.id
ORDER BY vote_count DESC;
```

This gives you a clear picture of which posts have the most votes, which helps you verify your API is returning correct counts.
