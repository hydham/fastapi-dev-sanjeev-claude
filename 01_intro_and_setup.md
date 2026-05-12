# Chapter 1: Introduction and Setup

## What Are We Actually Building?

Before a single line of code gets written, let's talk about what this course is and why it's structured the way it is. The instructor puts it plainly: this is a 19-hour course, and you might be wondering what on earth takes 19 hours to build an API. The answer is that this course isn't just about building an API — it's about understanding everything *around* an API that makes it production-ready.

By the end of this course you'll have built a fully featured social media API. Users can register, log in, create posts, read other people's posts, update and delete their own posts, and vote (like) posts they enjoy. That's the app. But along the way you'll learn SQL databases from scratch, two different ways to talk to a database from Python, how to secure your API with JWT tokens, how to write automated tests, how to deploy your app to a real server, how to Dockerize it, and how to set up a CI/CD pipeline with GitHub Actions so deployments happen automatically.

That's why it's 19 hours. Let's start from the very beginning.

---

## The Tech Stack

**Python** is the language. No surprises there.

**FastAPI** is the web framework. There are other popular Python web frameworks — Django and Flask being the most well-known — but the instructor chose FastAPI for a few specific reasons. First, it was designed with APIs in mind from day one. It's not a general-purpose web framework that happens to support APIs; building APIs is its entire purpose. Second, it's genuinely fast — both in performance and in how quickly you can spin up new endpoints. Third, and this is a big one: FastAPI automatically generates interactive documentation for your API. Every time you define a new route, FastAPI updates the docs for you. No manual documentation to maintain. The instructor calls this a game changer, and honestly it is.

**PostgreSQL** is the database. You'll hear it called "Postgres" throughout the course. The instructor points out that most SQL databases are fundamentally similar — if you learn Postgres, switching to MySQL or SQL Server later is mostly just learning the minor differences. Postgres was chosen because it's the instructor's favorite, and it has a great free tier on most cloud providers.

**SQLAlchemy** is the ORM (Object Relational Mapper). An ORM is a layer that sits between your Python code and your database, letting you write Python instead of raw SQL. The instructor will first show you how to work with raw SQL, and then migrate to SQLAlchemy — so you'll understand both approaches and can choose whichever fits your project.

---

## Installing Python on Mac

Open your web browser and search for "python". The first result should take you to python.org. Go to the Downloads section — the website will automatically detect that you're on a Mac and offer you the latest version. At the time of recording this was Python 3.9.6, but if you're watching later, just download whatever the latest version is as long as it's 3.7 or higher.

Download the installer, open it, and click through: Continue → Continue → Continue → Agree → Install. You'll be prompted for your password. Once you see the "Installation was successful" popup, Python is installed.

To verify it worked, open your Terminal (search for "Terminal" in Spotlight) and run:

```bash
python3 --version
```

You should see something like `Python 3.9.6`. The reason we type `python3` instead of just `python` is that Macs sometimes have Python 2 installed alongside Python 3, and we want to make sure we're talking to the right one.

---

## Installing Python on Windows

Search for "python" in your browser, go to python.org, hit Downloads, and download the latest version.

**Critical step**: When the installer opens, before clicking anything else, check the box that says **"Add Python 3.9 to PATH"**. Don't miss this. If you forget to check it, your computer won't be able to find Python from the command line, and things will break. If you realize you forgot, the easiest fix is to uninstall Python and reinstall it.

After installation, open Command Prompt (search for "cmd") and verify:

```bash
py -3 --version
```

You should see the Python version printed out. If you get an error saying the command isn't found, something went wrong with the installation — redo the process and make sure that PATH checkbox is checked.

---

## Installing VS Code

VS Code is the code editor (IDE) used throughout this course. It's free, works on all platforms, and has an enormous ecosystem of extensions.

Search for "VS Code" and download it from the Microsoft website. On Mac, open the downloaded file and drag VS Code to your Applications folder. On Windows, run the installer and click through the defaults.

Once VS Code opens, the first thing you want to do is install the Python extension. Click the Extensions icon in the left sidebar (it looks like four squares), search for "Python", and install the one made by Microsoft. This extension gives you:

- **IntelliSense**: auto-complete as you type
- **Linting**: underlines mistakes in your code
- **Debugging**: ability to step through your code line by line

After installing, go back to the file explorer view (the top icon in the left sidebar).

---

## Creating Your Project Folder

In VS Code, click "Open Folder" and navigate to wherever you want to store your projects. Create a new folder — the instructor calls it `fastapi` but you can name it whatever you want. Open that folder.

Right-click in the file explorer panel and create a new file called `main.py`. When you hit Enter, VS Code will activate the Python extension and automatically select a Python interpreter (the specific Python installation it'll use to run your code). You'll see the selected interpreter version in the bottom status bar.

If VS Code picked the wrong version or you want to change it, go to **View → Command Palette**, search for "Python: Select Interpreter", and pick the right one.

---

## What Are Virtual Environments and Why Do You Need Them?

Here's a problem that bites every developer eventually. Let's say you're working on Project A, and it needs FastAPI version 1.2. Later you start Project B, which needs FastAPI version 2.4. If you install version 2.4 globally on your machine to use it with Project B, it might break Project A if version 2.4 has changes that aren't backwards compatible.

You can't have two different versions of the same library installed globally at the same time. So what do you do?

**Virtual environments** solve this. A virtual environment is an isolated Python environment that belongs to one specific project. Each project gets its own bubble with its own installed packages. Project A's virtual environment has FastAPI 1.2. Project B's virtual environment has FastAPI 2.4. They never interfere with each other.

Think of it like this: instead of having one global toolbox that all your projects share, each project gets its own toolbox. You can have conflicting tools in different toolboxes because they're completely separated.

---

## Setting Up a Virtual Environment on Windows

In VS Code, go to **Terminal → New Terminal**. This opens a terminal directly inside VS Code so you don't have to flip between windows. By default it may open PowerShell, but you can switch to Command Prompt if you prefer.

To create a virtual environment, run:

```bash
py -3 -m venv venv
```

Breaking this down:
- `py -3` — use Python 3
- `-m venv` — run the `venv` module (the built-in tool for creating virtual environments)
- `venv` — the name of the folder it'll create for the environment (you can name this anything, but `venv` is the convention)

You'll see a new `venv` folder appear in your project. This folder contains a separate Python installation just for this project.

Now you need to tell VS Code to use this virtual environment's Python instead of the global one. Go to **View → Command Palette → Python: Select Interpreter**, click "Enter interpreter path", and type:

```
./venv/Scripts/python.exe
```

You'll see the status bar update to show you're now using the virtual environment's Python.

Finally, activate the virtual environment in your terminal by running:

```bash
venv\Scripts\activate.bat
```

After running this, you'll see `(venv)` appear at the start of your terminal prompt. This means your terminal is now using the virtual environment. **Every time you open a new terminal session, you need to run this command again to reactivate the environment.**

---

## Setting Up a Virtual Environment on Mac

Open the integrated terminal in VS Code (**Terminal → New Terminal**). Run:

```bash
python3 -m venv venv
```

Same breakdown as before — this creates a `venv` folder in your project directory.

To use this virtual environment's Python in VS Code: **View → Command Palette → Python: Select Interpreter → Enter interpreter path**, then type:

```
./venv/bin/python
```

To activate the environment in your terminal:

```bash
source venv/bin/activate
```

You'll see `(venv)` prepended to your terminal prompt when it's active. Just like Windows, you need to run this `source` command every time you open a new terminal window.

---

## Installing FastAPI

With your virtual environment active, install FastAPI by running:

```bash
pip install fastapi[all]
```

The `[all]` part installs FastAPI along with all of its optional dependencies. This includes things like `uvicorn` (the web server that actually runs your FastAPI app), `bcrypt` (for password hashing later), WebSocket support, and more. It's easier to install everything now than to go back and add individual packages later.

To see everything that got installed, run:

```bash
pip freeze
```

You'll see a long list of packages. Don't worry about understanding all of them right now — the important ones will show up as we use them throughout the course.

---

## Your First FastAPI App

Open `main.py` and type the following:

```python
from fastapi import FastAPI   # import the FastAPI class from the library

app = FastAPI()               # create an instance of FastAPI — this is your application

@app.get("/")                 # a decorator that registers this function as a GET route at "/"
def root():                   # the function that runs when someone hits that route
    return {"message": "Hello World"}  # FastAPI automatically converts this dict to JSON
```

Let's break down every single line because each one matters:

`from fastapi import FastAPI` — We're importing the FastAPI class from the library we just installed. This class is the core of everything.

`app = FastAPI()` — We create one instance of FastAPI and call it `app`. This variable name `app` is just a convention — you could call it anything, but `app` is what everyone uses and what the documentation uses.

`@app.get("/")` — This is a **decorator**. Decorators in Python are special functions that wrap around other functions and give them extra powers. This decorator does two things: it tells FastAPI that the function below it should respond to **GET** requests (one of the HTTP methods), and the `"/"` tells it to listen at the root URL path. Without this decorator, the function below it is just a regular Python function that FastAPI doesn't know about.

`def root():` — A regular Python function. The name doesn't matter — it's just a label for you. FastAPI uses the decorator, not the function name, to figure out what URL this handles.

`return {"message": "Hello World"}` — Whatever you return from this function gets sent back to whoever made the request. FastAPI automatically converts Python dictionaries into JSON (the standard data format for APIs).

---

## Running the App

To start your FastAPI server, run this in your terminal:

```bash
uvicorn app.main:app --reload
```

Breaking this apart:
- `uvicorn` — the web server (installed with FastAPI)
- `app.main` — the path to your file (`app` folder, `main.py` file)
- `:app` — the name of your FastAPI instance inside that file
- `--reload` — automatically restarts the server whenever you save changes to your code (great for development, don't use this in production)

Once it's running, you'll see something like:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

Open your browser and go to `http://127.0.0.1:8000`. You'll see:

```json
{"message": "Hello World"}
```

That's your API responding. `127.0.0.1` means "this machine" (also called localhost), and `8000` is the port number.

---

## The Auto-Generated Documentation

One of FastAPI's best features — go to `http://127.0.0.1:8000/docs`. You'll see a beautiful, interactive documentation page powered by Swagger UI. Every route you define automatically appears here. You can expand each route, see what data it expects, and even send real requests directly from the browser.

There's also a second documentation format at `http://127.0.0.1:8000/redoc` — same information, different visual style. Use whichever you prefer.

This documentation updates automatically every time you add or change a route. You never have to manually maintain it.

---

## The `--reload` Flag

Without `--reload`, every time you change your code you'd have to manually stop the server (Ctrl+C) and restart it. With `--reload`, FastAPI watches your files and restarts automatically when it detects a change. You'll see a message in the terminal like "WatchFiles detected changes... reloading" and your changes will be live instantly.

Only use `--reload` during development. In production, you don't want your server restarting every time any file changes.

---

## The Project Structure Going Forward

The instructor creates an `app` folder inside the project and moves `main.py` inside it. This is a cleaner way to organize things — all your application code lives inside the `app` package.

For Python to treat a folder as a "package" (a collection of Python files that can be imported), the folder needs a special file called `__init__.py`. Create an empty file with exactly that name inside your `app` folder. The double underscores on both sides are important — it's a Python convention.

Your project now looks like this:

```
fastapi/
├── app/
│   ├── __init__.py    ← makes this folder a Python package
│   └── main.py        ← your FastAPI application
└── venv/              ← virtual environment (don't touch this)
```

Because `main.py` is now inside the `app` folder, the command to run the server changes slightly:

```bash
uvicorn app.main:app --reload
```

The `app.main` part now means "look inside the `app` folder for a file called `main`". Everything else stays the same.
