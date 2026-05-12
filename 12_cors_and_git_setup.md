# Chapter 12: CORS, Git Setup, and Preparing for Deployment

## CORS — Why Your Browser Blocks Your Own API

You've been testing with Postman this whole time. Postman works fine. Everything looks great. Then someone tries to call your API from a web browser using JavaScript's `fetch()` and suddenly everything breaks.

The instructor demonstrates this live. He goes to `google.com`, opens Chrome DevTools (right-click → Inspect → Console tab), and types:

```javascript
fetch("http://localhost:8000")
  .then(res => res.json())
  .then(data => console.log(data))
```

The result: an error that says something like:
> "Access to fetch at 'http://localhost:8000' from origin 'https://www.google.com' has been blocked by CORS policy"

But then he goes to `http://localhost:8000` directly in the browser and runs the same fetch — it works perfectly.

Why the difference?

---

## What CORS Actually Is

**CORS** stands for **Cross-Origin Resource Sharing**. The "origin" of a web page is its protocol + domain + port. So `https://www.google.com` is one origin, and `http://localhost:8000` is a different origin.

By default, web browsers enforce a rule called the **Same-Origin Policy**: JavaScript running on page A can only make requests to the same origin as page A. So JavaScript running on `google.com` cannot make requests to `localhost:8000` — they're different origins.

This is a **browser-level security feature**. It's not FastAPI blocking you, it's the browser. Postman doesn't have this restriction because Postman isn't a web browser — it just sends HTTP requests directly, no browser security policies involved.

When the instructor ran fetch from `localhost:8000` directly, it worked because the page origin (`localhost:8000`) matched the API origin (`localhost:8000`). Same origin, no restriction.

**When does this matter for you?** When you deploy your API and your frontend (React, Vue, plain JavaScript, anything) is hosted on a different domain. Your API might be at `api.myapp.com` and your frontend at `myapp.com`. They're different origins, so the browser will block every request from the frontend to the API — unless you configure CORS.

---

## Fixing CORS in FastAPI

FastAPI has built-in CORS middleware. Add this to `main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Define which origins (domains) are allowed to talk to your API
# Each entry is a full URL including protocol
origins = [
    "https://www.google.com",    # example: allow Google to call your API
    "https://www.youtube.com",   # another example
    # In production: "https://yourfrontend.com"
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,       # only these domains can talk to the API
    allow_credentials=True,      # allow cookies/auth headers
    allow_methods=["*"],         # allow all HTTP methods (GET, POST, PUT, DELETE)
    allow_headers=["*"],         # allow all request headers
)

# ... rest of your routes and router registration
```

After adding this, the instructor tests again from `google.com` — the fetch now works. He then tests from `youtube.com` — it gets blocked again, because `youtube.com` isn't in the `origins` list.

**To allow any domain** (useful for a public API):

```python
origins = ["*"]  # allow everyone
```

The instructor sets this for now since they're deploying a demo app:

```python
origins = ["*"]
```

**Best practice for real apps:** Be explicit. Only include the actual domains your frontend uses. Adding `"*"` is convenient but gives any website permission to call your API on behalf of users.

---

## The .gitignore File

Before setting up git, you need to tell git which files to ignore. Create a file called `.gitignore` in your project root:

```
# Never commit these
.env                  # contains your real passwords and secrets
__pycache__/          # Python cache files, generated automatically  
venv/                 # virtual environment — too large, not needed
*.pyc                 # compiled Python files
```

**Why `.env` must never be committed:**
- It contains your real database password
- It may contain API keys, JWT secret keys, etc.
- Once committed, git history remembers it *forever* — even if you delete the file later, the secret is still in the git log
- Anyone with access to your repo can see it

**Why `venv/` shouldn't be committed:**
- It's large (contains all your installed packages including FastAPI itself)
- It's machine-specific (different OS, different Python version = different binaries)
- Anyone cloning your repo should create their own venv

---

## requirements.txt — Sharing Your Dependencies

Since we're not committing the `venv/` folder, how does someone else who clones your repo know what packages to install? That's what `requirements.txt` is for.

Generate it by running:

```bash
pip freeze > requirements.txt
```

`pip freeze` lists every installed package and its exact version. The `>` redirects that output into a file. The result looks like:

```
alembic==1.7.5
anyio==3.3.4
bcrypt==3.2.0
fastapi==0.70.0
...
```

Anyone cloning your repo just needs to run:

```bash
pip install -r requirements.txt
```

The `-r` flag means "install everything listed in this file." This installs every package at the exact version you were using.

---

## Setting Up Git

If you don't have git installed:

**Windows:** Download from git-scm.com, run the installer. **Important:** During installation, change the default branch name from `master` to `main` (GitHub now uses `main` as the default, and you want them to match).

**Mac/Linux:** Usually pre-installed. Verify with `git --version`.

Initialize git in your project directory:

```bash
git init
git add --all            # stage all files (except those in .gitignore)
git commit -m "initial commit"
```

If this is your first git commit on this machine, you'll get an error asking you to configure your identity:

```bash
git config --global user.email "your@email.com"
git config --global user.name "Your Name"
```

Run these, then retry the commit.

---

## Creating a GitHub Repository

1. Go to github.com, log in, click **New** (or the + icon)
2. Give it a name (e.g., `fastapi-course`)
3. Choose **Public** for now (easier to demonstrate; you can make it private later)
4. Don't check any of the "Initialize" options — your repo already has code
5. Click **Create repository**

GitHub will show you the commands to push an existing repo. Run them:

```bash
git branch -M main                          # rename branch to main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main                     # push code to GitHub
```

The `-u origin main` sets the default remote for future pushes. After this, you can just run `git push` without specifying origin and main every time.

A browser window will pop up asking you to authorize git to use GitHub. Authorize it, then the push completes.

Go to your GitHub page and refresh — all your code is now there. Except `.env`, `venv/`, and `__pycache__` which were excluded by `.gitignore`.

---

## Pushing Changes Going Forward

The general workflow for any code change:

```bash
git add --all                    # stage all changed files
git commit -m "description"      # commit with a message
git push                         # push to GitHub (or git push origin main)
```

That's it. Short, repeatable, and now you have a backup of all your code on GitHub.
