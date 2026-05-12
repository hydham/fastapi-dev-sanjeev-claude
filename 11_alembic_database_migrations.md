# Chapter 11: Alembic — Database Migrations Done Right

## The Problem SQLAlchemy Can't Solve

Here's something that bites you pretty quickly when working with SQLAlchemy: it's great at *creating* tables, but it refuses to *modify* them.

When your app starts up and SQLAlchemy runs `Base.metadata.create_all(bind=engine)`, it looks at each of your model classes and asks: "Does a table with this name already exist in the database?" If the answer is **no**, it creates it. If the answer is **yes**, it does absolutely nothing — no matter what changes you've made to the model.

The instructor demonstrates this live. He adds a `phone_number` column to the `User` model:

```python
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, nullable=False)
    email = Column(String, nullable=False, unique=True)
    password = Column(String, nullable=False)
    phone_number = Column(String)   # ← newly added
    created_at = Column(TIMESTAMP(timezone=True), nullable=False, server_default=text('now()'))
```

He saves, the app reloads, he goes to pgAdmin, refreshes the `users` table properties — and the `phone_number` column is nowhere to be found. SQLAlchemy completely ignored the change because the `users` table already existed.

The only workaround so far has been dropping all tables and restarting the app. That's fine in development, but in production that means destroying all your data. Completely unacceptable.

This is exactly the problem that **Alembic** solves.

---

## What Alembic Is

Alembic is a **database migration tool** for SQLAlchemy. It lets you:

- Make incremental, tracked changes to your database schema
- Roll back to any previous state at any time
- Track database changes in git, just like code changes
- Auto-generate migration scripts from your SQLAlchemy models

The mental model is exactly like git for your database. Just as git lets you see every change to your code and roll back to any commit, Alembic lets you see every change to your database schema and roll back to any revision.

Before starting, the instructor does some cleanup: he removes the demo `phone_number` column from the model, stops the FastAPI server, and **drops all existing tables** in pgAdmin (dropping with CASCADE to handle foreign key constraints). He's starting from a completely clean database to walk through how you'd set this up from scratch.

---

## Installing and Initializing Alembic

```bash
pip install alembic
```

Once installed, you initialize Alembic in your project:

```bash
alembic init alembic
```

This creates:
- An `alembic/` folder (outside of `app/`) containing all migration files
- An `alembic.ini` configuration file in the project root

Your project structure now looks like:

```
fastapi/
├── alembic/           ← new
│   ├── env.py         ← the main config file
│   ├── versions/      ← your individual migration files live here
│   └── ...
├── alembic.ini        ← new
├── app/
│   ├── main.py
│   ├── models.py
│   └── ...
```

---

## Configuring Alembic — Two Critical Steps

### Step 1: Connect Alembic to Your SQLAlchemy Models

Open `alembic/env.py`. Find the line that says:

```python
target_metadata = None
```

Change it to:

```python
from app.models import Base   # ← import your Base class

target_metadata = Base.metadata  # ← point to your models
```

**Important correction the instructor caught on camera:** His first instinct was to import `Base` from `app.database`. This technically works for the connection but Alembic won't be able to detect your models for auto-generation. The correct import is from `app.models` — that's where your table classes are defined, so that's what Alembic needs to scan.

### Step 2: Connect Alembic to Your Database

Open `alembic.ini` and find the line:

```ini
sqlalchemy.url = driver://user:pass@localhost/dbname
```

Rather than hardcoding credentials here (which is just as bad as hardcoding them anywhere else), override this value in `env.py` instead. In `env.py`, find the `config` object and add:

```python
from app.config import settings  # import your Pydantic settings

# Override the URL from alembic.ini with the value from environment variables
config.set_main_option(
    "sqlalchemy.url",
    f"postgresql+psycopg2://{settings.database_username}:{settings.database_password}"
    f"@{settings.database_hostname}/{settings.database_name}"
)
```

This way your database credentials come from your `.env` file, not hardcoded in your config. Now Alembic will use the same environment variables as the rest of your app.

---

## How Migrations Work — The Upgrade/Downgrade Pattern

Every change to your database schema is tracked as a **revision** — a file in the `alembic/versions/` folder. Each revision has two functions:

```python
def upgrade():
    # Code that applies the change (creates table, adds column, etc.)
    pass

def downgrade():
    # Code that reverses the change (drops table, removes column, etc.)
    pass
```

The upgrade runs when you move forward. The downgrade runs when you roll back. You define both.

Alembic keeps a special table called `alembic_version` in your PostgreSQL database. It stores the current revision ID so Alembic always knows exactly what state your database is in.

---

## Walking Through the Full Migration History

The instructor walks through building the schema incrementally, exactly as the project evolved, so you can see how a real migration history looks.

### Revision 1: Create the Posts Table

```bash
alembic revision -m "create post table"
```

This creates a file like `alembic/versions/d18_create_post_table.py`. Open it and fill in the `upgrade` and `downgrade` functions:

```python
from alembic import op
import sqlalchemy as sa

def upgrade():
    op.create_table(
        'posts',
        sa.Column('id', sa.Integer(), nullable=False, primary_key=True),
        sa.Column('title', sa.String(), nullable=False),
    )
    # Note: the instructor intentionally starts with just two columns
    # to demonstrate adding columns incrementally in later revisions

def downgrade():
    op.drop_table('posts')
```

Run this migration:

```bash
alembic upgrade d18   # use the actual revision ID from your file
# OR
alembic upgrade head  # run to the latest revision
```

Go to pgAdmin, refresh — you'll see both the `posts` table and a new `alembic_version` table created automatically. The `alembic_version` table contains one row with the current revision ID.

### Revision 2: Add Content Column

```bash
alembic revision -m "add content column to post table"
```

```python
def upgrade():
    op.add_column('posts', sa.Column('content', sa.String(), nullable=False))

def downgrade():
    op.drop_column('posts', 'content')
```

Now you can see the **downgrade in action**:

```bash
alembic current          # shows what revision you're on
alembic heads            # shows what the latest revision is
alembic upgrade head     # go to latest
alembic downgrade -1     # go back one step (removes the content column)
alembic upgrade +1       # go forward one step (adds it back)
alembic upgrade head     # jump straight to latest
```

The content column appears and disappears exactly as expected. This is the power of migration tools.

### Revision 3: Add Users Table

```bash
alembic revision -m "add user table"
```

```python
def upgrade():
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('email', sa.String(), nullable=False),
        sa.Column('password', sa.String(), nullable=False),
        sa.Column(
            'created_at',
            sa.TIMESTAMP(timezone=True),
            server_default=sa.text('now()'),
            nullable=False
        ),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('email')
    )
    # Note: PrimaryKeyConstraint is an alternative way to set primary keys
    # instead of passing primary_key=True inside the Column()
    # Both approaches work — use whichever you prefer

def downgrade():
    op.drop_table('users')
```

### Revision 4: Add Foreign Key to Posts

This revision adds the `owner_id` column to posts and creates the foreign key relationship to the users table:

```bash
alembic revision -m "add foreign key to post table"
```

```python
def upgrade():
    # Step 1: Add the column
    op.add_column(
        'posts',
        sa.Column('owner_id', sa.Integer(), nullable=False)
    )
    # Step 2: Create the foreign key constraint
    op.create_foreign_key(
        'posts_users_fk',          # name of the constraint (arbitrary)
        source_table='posts',       # table WITH the foreign key column
        referent_table='users',     # table being pointed TO
        local_cols=['owner_id'],    # column in posts
        remote_cols=['id'],         # column in users
        ondelete='CASCADE'          # delete posts when user is deleted
    )

def downgrade():
    op.drop_constraint('posts_users_fk', table_name='posts')
    op.drop_column('posts', 'owner_id')
```

**Note on the downgrade order:** You must drop the constraint *before* dropping the column. If you try to drop the column first, the constraint still references it and PostgreSQL will throw an error.

### Revision 5: Add Published and Created At to Posts

```bash
alembic revision -m "add last few columns to posts table"
```

```python
def upgrade():
    op.add_column(
        'posts',
        sa.Column('published', sa.Boolean(), nullable=False, server_default='TRUE')
    )
    op.add_column(
        'posts',
        sa.Column(
            'created_at',
            sa.TIMESTAMP(timezone=True),
            nullable=False,
            server_default=sa.text('now()')
        )
    )

def downgrade():
    op.drop_column('posts', 'published')
    op.drop_column('posts', 'created_at')
```

---

## Auto-Generation — The Real Power Feature

Here's where Alembic becomes genuinely impressive. Instead of writing migration files by hand, you can have Alembic **compare your SQLAlchemy models against your actual database** and generate the migration for you.

At this point, the instructor's database is missing the `votes` table (which is defined in `models.py`). Instead of writing the migration manually, he uses:

```bash
alembic revision --autogenerate -m "auto vote"
```

Open the generated file and look — Alembic has already written the entire `upgrade` function:

```python
def upgrade():
    op.create_table(
        'votes',
        sa.Column('post_id', sa.Integer(), nullable=False),
        sa.Column('user_id', sa.Integer(), nullable=False),
        sa.ForeignKeyConstraint(['post_id'], ['posts.id'], ondelete='CASCADE'),
        sa.ForeignKeyConstraint(['user_id'], ['users.id'], ondelete='CASCADE'),
        sa.PrimaryKeyConstraint('post_id', 'user_id')
    )
```

It detected the `Vote` model in your code, compared it to the database (which has no `votes` table), and generated the exact SQL needed. Including the composite primary key and both foreign keys. Run it:

```bash
alembic upgrade head
```

Refresh pgAdmin — the votes table exists with all the correct constraints.

**The auto-generate workflow for future changes:** Add a column to a model, run `alembic revision --autogenerate -m "description"`, inspect the generated file, run `alembic upgrade head`. That's it.

To demonstrate: the instructor adds the `phone_number` column back to the User model, runs `--autogenerate`:

```bash
alembic revision --autogenerate -m "add phone number"
```

The generated file contains `op.add_column('users', sa.Column('phone_number', sa.String(), nullable=True))`. Run `alembic upgrade head` — the column appears in pgAdmin without dropping any tables or losing any data.

---

## Alembic Command Reference

```bash
# Show current revision of the database
alembic current

# Show all revisions in history
alembic history

# Show the latest revision (the "head")
alembic heads

# Upgrade to a specific revision
alembic upgrade <revision_id>

# Upgrade to latest
alembic upgrade head

# Upgrade by N steps
alembic upgrade +1
alembic upgrade +2

# Downgrade to a specific revision
alembic downgrade <revision_id>

# Downgrade by N steps
alembic downgrade -1

# Create a new revision manually
alembic revision -m "description of change"

# Create a revision using auto-detection from SQLAlchemy models
alembic revision --autogenerate -m "description"
```

---

## What to do with `models.Base.metadata.create_all()` in main.py

Now that you have Alembic managing your schema, the `models.Base.metadata.create_all(bind=engine)` line in `main.py` is redundant. The instructor comments it out:

```python
# models.Base.metadata.create_all(bind=engine)
# We no longer need this — Alembic handles schema creation now
```

You can leave it if you want — it won't break anything (if tables already exist, SQLAlchemy just skips them). But it's cleaner to remove it since Alembic is now the single source of truth for your schema.

**The rule going forward:**
- **Development machine:** Create revisions with `alembic revision` or `--autogenerate`, test them, then push to git
- **Production server:** Never create revisions there. Just `git pull` the latest code (which includes the new revision files) and run `alembic upgrade head`

You never run `alembic revision` in production. You only run `alembic upgrade`.
