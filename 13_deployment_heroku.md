# Chapter 13: Deploying to Heroku

## Two Deployment Methods

This course covers two deployment scenarios. This chapter covers **Heroku** — the easiest option with a generous free tier. No credit card required, no cloud account needed. Perfect for showing off your project.

The next deployment method (Chapter 14) covers deploying to an Ubuntu server, which is what you'd do in a real production environment.

---

## What Heroku Is

Heroku is a Platform-as-a-Service (PaaS). You push your code to Heroku (via git), and Heroku handles building it, running it, and keeping it alive. You don't have to configure servers, operating systems, networking, or any of that.

The free tier runs your app on a "dyno" (Heroku's term for a container/process). It's enough for demos and small projects.

---

## Setup: Create a Heroku Account and Install the CLI

1. Create a free account at heroku.com
2. Download and install the Heroku CLI from the setup page
3. Close and reopen your terminal after installing
4. Verify: `heroku --version` should print a version number
5. Log in: `heroku login` → press any key → browser opens → log in → done

---

## Create Your Heroku App

```bash
heroku create fast-api-sanjeev
```

Replace `fast-api-sanjeev` with a unique name. App names are global across all Heroku users — if someone else has it, you'll get an error and need to try another name.

After running this:
- Heroku creates your app in your dashboard
- It adds a `heroku` git remote to your local repo

Verify the remote was added:

```bash
git remote
# output:
# heroku
# origin
```

`origin` points to GitHub. `heroku` points to Heroku's servers. This is how deployment works — instead of `git push origin main`, you'll do `git push heroku main`.

---

## The Procfile — Telling Heroku How to Start Your App

Heroku doesn't know this is a FastAPI app. It needs explicit instructions on what command to run. That's what the `Procfile` is.

Create a file called `Procfile` (capital P, no extension) in your project root:

```
web: uvicorn app.main:app --host=0.0.0.0 --port=${PORT:-5000}
```

Breaking this down:
- `web:` — this is a web process (responds to HTTP requests)
- `uvicorn app.main:app` — the same command you run locally
- `--host=0.0.0.0` — listen on all network interfaces (not just localhost)
- `--port=${PORT:-5000}` — use the port Heroku provides via the `PORT` environment variable. The `:-5000` is a fallback default if `PORT` isn't set

**Why the `PORT` variable?** Heroku assigns a random port each time your dyno starts. You can't hardcode `8000` — Heroku won't route traffic to it. The `${PORT}` syntax reads Heroku's environment variable at runtime.

Note: no `--reload` flag. Reload is for development only. Don't use it in production.

---

## Deploy for the First Time

```bash
git add --all
git commit -m "added Procfile"
git push heroku main
```

Heroku will install Python, install your packages from `requirements.txt`, and start your app. Watch the output — you'll see each step.

When it finishes, go to your app URL (shown in the terminal output, or run `heroku apps:info APP_NAME`). At this point you'll probably see a 500 error. That's expected.

---

## Reading the Logs

Heroku has a built-in log viewer:

```bash
heroku logs --tail
```

The `--tail` flag (or `-t`) streams logs in real time as they happen. Without it, you just see recent logs.

After running this, you'll see something like:

```
ValidationError for settings: database_hostname field required
```

The app crashes because it has no environment variables. Just like when you first set things up locally, Pydantic's `Settings` class is checking for all the required variables and finding none.

---

## Setting Up the Heroku Postgres Database

You need a database. Heroku has a free PostgreSQL add-on:

```bash
heroku addons:create heroku-postgresql:hobby-dev
```

`hobby-dev` is the free tier. This spins up a PostgreSQL database and automatically adds a `DATABASE_URL` environment variable to your app's config.

To see your database credentials, go to your Heroku dashboard → select your app → Resources → click on "Heroku Postgres" → Settings → View Credentials.

You'll see:
- **Host** — something like `ec2-xx-xx-xx-xx.compute-1.amazonaws.com`
- **Database** — a long random name like `d8aef72rbs0e2`
- **User** — a username
- **Port** — `5432`
- **Password** — a long random string

---

## Setting Environment Variables in Heroku

Go to your Heroku app dashboard → Settings → Config Vars (or use the CLI). You need to add all the variables your `Settings` class expects:

```bash
# From Heroku dashboard → Settings → Reveal Config Vars → Add:
DATABASE_HOSTNAME = ec2-xx-xx-xx.compute-1.amazonaws.com
DATABASE_PORT = 5432
DATABASE_PASSWORD = your_heroku_db_password
DATABASE_NAME = your_heroku_db_name
DATABASE_USERNAME = your_heroku_db_username
SECRET_KEY = 09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7
ALGORITHM = HS256
ACCESS_TOKEN_EXPIRE_MINUTES = 60
```

Use your real Heroku database credentials from the previous step. The `SECRET_KEY` doesn't have to match your development one — it just needs to be a long random string.

---

## Restart the Dyno

After setting environment variables, restart the app:

```bash
heroku ps:restart
```

Then tail the logs again:

```bash
heroku logs --tail
```

You should now see the app starting successfully — no more `ValidationError`.

But if you try to make API requests, you'll get database errors. You have a database, but no tables yet.

---

## Running Alembic Migrations on Heroku

Since you're using Alembic, all your migration files are already in git. Heroku has them. You just need to run the migrations against the Heroku database.

```bash
heroku run "alembic upgrade head"
```

`heroku run` executes a command inside your Heroku app's environment. The command runs in a temporary container with your code and environment variables, then exits.

Watch the output — you'll see all your revisions being applied one by one, exactly like when you ran it locally.

After this, go to pgAdmin and connect to the Heroku database (using the credentials from the Heroku Postgres settings). You'll see all your tables created.

---

## Test the Live App

Get your app URL:

```bash
heroku apps:info fast-api-sanjeev
# Look for "Web URL"
```

Try it in your browser or Postman. Create a user, log in, create posts — everything should work.

---

## Pushing Updates

Making a code change and deploying to Heroku:

```bash
git add --all
git commit -m "made some changes"
git push origin main     # push to GitHub (optional but good practice)
git push heroku main     # deploy to Heroku
```

**If your change includes database schema changes** (new Alembic revision):

```bash
git push heroku main
heroku run "alembic upgrade head"
```

That's the full update cycle.

---

## Common Issues and What Caused Them

**App crashed, getting H10 error on Heroku:**
Run `heroku logs --tail` and look for the actual Python error. Usually it's a missing environment variable or a database connection issue.

**`alembic upgrade head` fails:**
Check that your `DATABASE_URL` environment variable is set correctly. Also make sure your `alembic/env.py` is pulling from `settings.database_*` variables.

**"Requested access to resource denied" when pushing:**
Your Heroku app remote might not be set up. Run `heroku git:remote -a YOUR_APP_NAME`.

**Database tables missing after first deploy:**
You need to run `heroku run "alembic upgrade head"` — Heroku doesn't do this automatically.
