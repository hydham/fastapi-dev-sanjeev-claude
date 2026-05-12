# Chapter 15: Docker — Containerizing Your FastAPI App

## Why Docker?

The main problem Docker solves: **"It works on my machine."**

You've spent days setting up your Ubuntu server — installing Python, pip, virtualenv, PostgreSQL, configuring everything just right. A colleague wants to run the same app. They have to repeat all those steps. There's always something different — different Python version, different OS version, a package installs differently — and things break.

Docker packages your entire application and its environment into a **container image**: a self-contained unit that includes the OS, Python, all dependencies, and your code. The image runs identically everywhere — your laptop, a colleague's Mac, a Linux server, a cloud cluster.

The instructor notes: you don't *have* to Dockerize your app. Your Ubuntu server deployment works fine without Docker. But Docker is worth knowing because it's now standard in most development workflows.

---

## Key Concepts

**Image** — A read-only blueprint for creating containers. Like a class in Python.

**Container** — A running instance of an image. Like an object (instance) created from a class.

**Dockerfile** — A text file with instructions for building an image.

**Docker Hub** — A public registry of pre-built images (like GitHub but for Docker images).

**Docker Compose** — A tool for running multiple containers together using a YAML config file, instead of running long `docker run` commands manually.

---

## The Dockerfile

Create a file named `Dockerfile` (capital D, no extension) in your project root:

```dockerfile
# Start from the official Python 3.9.7 image
FROM python:3.9.7

# Set the working directory inside the container
# All subsequent commands run from this directory
WORKDIR /usr/src/app

# Copy requirements.txt first — BEFORE copying all your code
# This is a critical optimization (explained below)
COPY requirements.txt ./

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Now copy the rest of your code
COPY . .

# The command to run when the container starts
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Why Copy requirements.txt Before the Code?

Docker builds images in layers. Each instruction (`FROM`, `COPY`, `RUN`, `CMD`) creates a new layer. Docker caches each layer. If nothing changed in a layer, Docker skips rebuilding it and uses the cache.

Here's the important part: **Docker rebuilds all layers from the first changed layer onwards.**

If you copy your code first and then install dependencies:
```dockerfile
COPY . .                             # Layer 3
RUN pip install -r requirements.txt  # Layer 4
```

Every time you change *any* code file, Layer 3 changes → Docker has to rerun `pip install` every single time. That's slow.

But with the optimized order:
```dockerfile
COPY requirements.txt ./             # Layer 3
RUN pip install -r requirements.txt  # Layer 4 — cached unless requirements.txt changes
COPY . .                             # Layer 5 — only this reruns when code changes
```

Now pip install is only rerun when `requirements.txt` changes (rarely). Code changes only trigger the last `COPY`. Much faster.

---

## Build the Image

```bash
docker build -t fastapi .
```

- `build` — build an image
- `-t fastapi` — name (tag) the image "fastapi"
- `.` — context (where the Dockerfile is — current directory)

Watch the output as it runs each layer. First build is slow. Subsequent builds with only code changes are fast (cached layers).

List your images:

```bash
docker image ls
```

---

## Docker Compose — Dev and Prod Configurations

Instead of typing long `docker run` commands, use Docker Compose. Create `docker-compose.yml` for development:

```yaml
version: "3"

services:
  api:
    build: .          # build from Dockerfile in current directory
    depends_on:       # start postgres BEFORE api
      - postgres
    ports:
      - "8000:8000"   # host_port:container_port
    volumes:
      - .:/usr/src/app:ro  # bind mount: sync local code to container (read-only)
    command: uvicorn app.main:app --host=0.0.0.0 --port=8000 --reload
    # Override the Dockerfile CMD to add --reload for development
    environment:
      - DATABASE_HOSTNAME=postgres
      # Note: "postgres" is the service name below — Docker's DNS resolves it
      - DATABASE_PORT=5432
      - DATABASE_PASSWORD=password123
      - DATABASE_NAME=fastapi
      - DATABASE_USERNAME=postgres
      - SECRET_KEY=09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7
      - ALGORITHM=HS256
      - ACCESS_TOKEN_EXPIRE_MINUTES=60

  postgres:
    image: postgres     # use the pre-built official Postgres image from Docker Hub
    environment:
      - POSTGRES_PASSWORD=password123
      - POSTGRES_DB=fastapi   # auto-creates this database on first start

volumes:
  postgres-db:          # named volume — persists data even when container is removed
```

### The Bind Mount Explained

Without the volume mount, your container has a snapshot of your code from when you built the image. If you change a file, nothing updates in the container.

```yaml
volumes:
  - .:/usr/src/app:ro
```

This syncs your current directory (`.`) with `/usr/src/app` inside the container in real time. Change a file → container sees it instantly. The `ro` means read-only — the container can't write to your local files.

Combined with `--reload` in the command, the app restarts automatically when you change code.

### How Docker DNS Works

Notice `DATABASE_HOSTNAME=postgres`. The value `postgres` is the **service name** from the docker-compose file. Docker Compose creates an internal network where services can reach each other by their service names.

So your FastAPI container doesn't connect to `localhost` — it connects to `postgres` (the service name). Docker DNS resolves `postgres` to the IP of the postgres container automatically. No IP addresses needed.

---

## Running with Docker Compose

Start everything:

```bash
docker compose up -d      # -d = detached (runs in background)
```

Stop everything:

```bash
docker compose down
```

**The `--build` flag** — if you changed the Dockerfile or added a new dependency to `requirements.txt`, you need to force a rebuild:

```bash
docker compose up -d --build
```

Without `--build`, Docker uses the cached image even if something changed.

---

## The Bind Mount Problem + Fix

The instructor runs into a classic Docker dev issue. He changes code (adds exclamation marks to the root response), saves, sends a request — still gets the old response.

He investigates by entering the container:

```bash
docker exec -it fastapi_api_1 bash
# Inside container:
cat app/main.py    # see the current file content
```

The file IS updated (the bind mount is working). But the app isn't reloading.

The fix: the `--reload` flag needs to be in the `command` in docker-compose.yml (not the Dockerfile CMD). After verifying it's there, he does `docker compose down` and `docker compose up -d` again. Now changes reflect immediately.

---

## Separate Dev and Production Docker Compose Files

Your dev compose file has `--reload`, bind mounts, and hardcoded credentials. Production should have none of those. Create two files:

**`docker-compose-dev.yml`** (what we've been building):
```yaml
# ... dev configuration with --reload, bind mounts, hardcoded env vars
```

**`docker-compose-prod.yml`** (for production):
```yaml
version: "3"

services:
  api:
    image: sloppy-networks/fastapi    # pull from Docker Hub instead of building
    depends_on:
      - postgres
    ports:
      - "80:8000"   # expose on port 80 in production
    environment:
      # Reference environment variables from the HOST machine
      # No hardcoded values
      - DATABASE_HOSTNAME=${DATABASE_HOSTNAME}
      - DATABASE_PORT=${DATABASE_PORT}
      - DATABASE_PASSWORD=${DATABASE_PASSWORD}
      - DATABASE_NAME=${DATABASE_NAME}
      - DATABASE_USERNAME=${DATABASE_USERNAME}
      - SECRET_KEY=${SECRET_KEY}
      - ALGORITHM=${ALGORITHM}
      - ACCESS_TOKEN_EXPIRE_MINUTES=${ACCESS_TOKEN_EXPIRE_MINUTES}
    # No volume bind mount
    # No --reload command override

  postgres:
    image: postgres
    environment:
      - POSTGRES_PASSWORD=${DATABASE_PASSWORD}
      - POSTGRES_DB=${DATABASE_NAME}
    volumes:
      - postgres-db:/var/lib/postgresql/data

volumes:
  postgres-db:
```

Key differences in production:
- Uses `image: username/fastapi` (pulls from Docker Hub) instead of `build: .`
- Environment variables read from the HOST machine's env vars with `${VAR_NAME}`
- No bind mount (code is baked into the image)
- No `--reload` command override
- Port 80 instead of 8000

**To run a non-default compose file:**

```bash
docker compose -f docker-compose-dev.yml up -d
docker compose -f docker-compose-prod.yml up -d
```

---

## Pushing to Docker Hub

Create an account and a repository on hub.docker.com. Create the repo named `fastapi` (or whatever you want).

Get an access token:
1. Docker Hub → Account Settings → Security → New Access Token
2. Copy the token (shown only once)

Log in from your terminal:

```bash
docker login
# Enter your Docker Hub username and the access token as password
```

Tag your image to match the Docker Hub format:

```bash
docker image tag fastapi_api sloppy-networks/fastapi
# format: docker image tag LOCAL_IMAGE_NAME DOCKERHUB_USERNAME/REPO_NAME
```

Push it:

```bash
docker push sloppy-networks/fastapi
```

Now anyone can pull this image with `docker pull sloppy-networks/fastapi`.

---

## Important Limitation of Docker Volumes

The instructor emphasizes this: **container data is lost when containers are removed** (not stopped, but removed with `docker compose down`).

For the PostgreSQL container, data lives at `/var/lib/postgresql/data` inside the container. Without a volume, running `docker compose down` deletes this forever.

The named volume `postgres-db:/var/lib/postgresql/data` persists this data on your host machine. Even if you remove and recreate the container, the data remains.

```yaml
volumes:
  - postgres-db:/var/lib/postgresql/data  # named volume
```

And at the bottom of the compose file:

```yaml
volumes:
  postgres-db:  # declare the named volume here
```

This is why the named volume declaration at the bottom is required — it registers the volume so Docker knows it's intentionally persistent.
