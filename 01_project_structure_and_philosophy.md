# Chapter 1: Project Structure and Philosophy

## Before We Write a Single Line of Code

Here's something most tutorials skip: before you worry about *what* your app does, you should think about *how it's going to grow*. A project that starts as 200 lines can become 20,000 lines over a year. If you haven't thought about structure upfront, that growth is going to be painful — you'll spend more time untangling spaghetti than building features.

This is what people mean when they say a project should be **scalable**. But scalable is one of those words that gets thrown around so much it loses meaning, so let's actually break it down into four concrete things.

---

## What "Scalable" Actually Means

**Scaling with size** is the most obvious one. Your codebase is going to grow. New features, bug fixes, refactors — it all adds up. A well-structured project means that as it grows, you're not constantly fighting the structure. You're not asking "wait, where does this new thing even go?" every time you add something.

**Scaling with your team** is about predictability. If you're the only developer, you always know where things are because you put them there. But the moment a second or third developer joins, that mental map breaks. You need a structure where the answer to "where should I add this?" is obvious to everyone, not just you.

**Scaling with environments** is about the boring-but-critical stuff. Your app probably runs in at least three places: your laptop (development), a staging server (where you test before going live), and production (the real thing). Configuration — things like database passwords, API keys, feature flags — needs to be managed cleanly so switching between these environments is a non-event. No manual copy-pasting of values, no hardcoded secrets in the code.

**Scaling with speed** means your day-to-day developer experience stays fast. Tests should run quickly. Setting up a fresh local environment should take minutes, not hours. If your Docker setup works locally, it should work in the cloud too without surprises.

With that framing in mind, let's look at what the actual folder structure looks like.

---

## The Top-Level Layout

When you open this project, the very first thing you see is this:

```
my_project/
│
├── app/              ← your actual application code lives here
├── tests/            ← your tests live here (separate from app!)
│
├── .env              ← local environment variables (never commit this!)
├── .gitignore        ← tells git what to ignore
├── .python-version   ← locks the Python version for this project
├── docker-compose.yml ← for running the app locally with Docker
├── Dockerfile        ← instructions for building the app container
├── pyproject.toml    ← project dependencies and metadata
├── uv.lock           ← auto-generated lockfile from UV
└── README.md         ← the "how do I even run this?" guide
```

The most important design decision here is the separation of `app/` and `tests/`. A lot of beginners put test files right next to the code they're testing, like `users.py` and `users_test.py` in the same folder. That works fine when you have five files. It becomes a mess when you have fifty. Keeping tests in their own top-level folder means your application code stays clean, and your test folder mirrors the app structure so finding a test is always intuitive.

Speaking of mirroring — this is intentional and worth emphasizing. The folder structure inside `tests/` deliberately echoes the structure inside `app/`. If you have `app/api/v1/users.py`, there's a corresponding `tests/api/v1/test_users.py`. This one convention alone saves a surprising amount of time when you're trying to find where a test lives or where to add a new one.

---

## Inside the `app/` Folder

Now let's go one level deeper:

```
app/
├── api/
│   └── v1/
│       └── users.py     ← the HTTP routes (thin layer, just routing)
│
├── core/
│   ├── config.py        ← app-wide configuration
│   └── logging.py       ← logging setup
│
├── database/
│   └── db.py            ← SQLAlchemy engine, session, and schema
│
├── models/
│   └── user.py          ← Pydantic schemas (request/response shapes)
│
├── services/
│   └── user_service.py  ← actual business logic lives here
│
└── main.py              ← entry point, wires everything together
```

Each folder has a clear, single responsibility. `api/` handles HTTP. `core/` handles cross-cutting concerns (config, logging) that are needed everywhere. `database/` deals with persistence. `models/` defines the data shapes. `services/` is where the actual work happens.

The beauty of this layout is that when something breaks or needs to change, you know *exactly* where to look. Database problem? Go to `database/`. Need to change an API response shape? Go to `models/`. Want to add a new business rule? Go to `services/`.

You'll also notice the `api/v1/` nesting. The `v1` part exists because APIs sometimes need to evolve in breaking ways — a `v2` of an endpoint might return a completely different shape. Versioning your API from the start means you can make that change without breaking existing clients.

---

## The Root Files Explained

The files sitting at the root of the project aren't just clutter — each one has a specific job.

**`pyproject.toml`** is the modern way to describe a Python project. It lists your dependencies, specifies what Python version is required, points to your README, and sets a version number for your project. Think of it as your project's ID card.

**`.env`** is where you store secrets and environment-specific values for local development — things like your database username, password, or a secret key. This file is only for your machine. It never, ever gets committed to git (more on why in Chapter 3). When you deploy to the cloud, these values are set directly as environment variables in the cloud provider's dashboard instead.

**`.gitignore`** explicitly lists things that should not be tracked by git. The `.env` file is in here. So is the virtual environment folder, Python cache files (`__pycache__`), and anything else that's either auto-generated or sensitive.

**`.python-version`** is a simple one-liner file (e.g., `3.13`) that tells tools like `pyenv` or `UV` which Python version this project uses. This ensures every developer on the team — and the CI server — is running the exact same version.

**`docker-compose.yml`** is how you run the whole app locally with one command (`docker compose up`). It spins up your app container and any other services it needs (like a database). The goal is that your local setup is as close to the cloud setup as possible.

**`Dockerfile`** contains the step-by-step instructions for building the Docker image of your app. When you deploy to the cloud, you're essentially shipping this image.

**`uv.lock`** is auto-generated by UV (the dependency manager used in this project) and should be committed to git. It locks every dependency to an exact version, so `uv sync` on any machine produces the exact same environment. Think of it as a snapshot of your working dependency tree.

---

## The Mental Model to Carry Forward

Before moving on, here's the mental model that ties this whole chapter together: **every piece of code in this project has one home, and that home is obvious**.

Business logic doesn't leak into routes. Database queries don't live in config files. Tests don't sit next to application code. This separation isn't about being pedantic — it's about being kind to your future self (and your teammates) six months from now when you need to find something fast.

In the next chapter, we'll open up each of those `app/` folders and look at the actual code inside them.
