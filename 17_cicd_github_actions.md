# Chapter 17: CI/CD with GitHub Actions — Automated Testing and Deployment

## What CI/CD Actually Is (No Fluff)

People make CI/CD sound complicated. It isn't.

A CI/CD tool gives you **a computer on the internet** (called a "runner") that you can give a list of commands to run automatically whenever something happens (like a git push).

That's it. It's a remote machine that runs a script. The script is just the same commands you run manually:
- `pip install -r requirements.txt`
- `pytest`
- `git push heroku main`

The only difference is it happens automatically every time you push code, without you having to do anything.

**CI (Continuous Integration):** Automated steps that build and test your code.
**CD (Continuous Delivery):** Automated steps that deploy the tested code to production.

---

## The Manual Process (What We're Automating)

Currently, deploying a change involves:

1. Make code changes
2. `git add --all && git commit -m "changes"`
3. `git push origin main` (to GitHub)
4. Run `pytest` manually to verify nothing broke
5. `git push heroku main` (to deploy)
6. SSH into Ubuntu server, `git pull`, `sudo systemctl restart api`

Steps 3-6 after the commit should be automatic. That's what we're building.

---

## GitHub Actions Setup

GitHub Actions is built into GitHub — no separate tool to install. Workflows are defined in YAML files stored in `.github/workflows/` in your repo.

Create the directory and file:

```
fastapi/
├── .github/
│   └── workflows/
│       └── build-deploy.yml    ← your workflow file
```

---

## The Workflow File Structure

```yaml
name: Build and Deploy Code

# When to run this workflow
on: [push, pull_request]
# This runs on every push and every pull request to any branch
# To restrict to specific branches:
# on:
#   push:
#     branches: [main, dev]
#   pull_request:
#     branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest    # the OS of the runner machine
    
    # Environment for this job (where secrets come from)
    environment:
      name: testing
    
    # Environment variables for this job
    env:
      DATABASE_HOSTNAME: localhost
      DATABASE_PORT: 5432
      DATABASE_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
      DATABASE_NAME: fastapi
      DATABASE_USERNAME: postgres
      SECRET_KEY: ${{ secrets.SECRET_KEY }}
      ALGORITHM: HS256
      ACCESS_TOKEN_EXPIRE_MINUTES: 60
    
    # Services run as Docker containers alongside the runner
    services:
      postgres:
        image: postgres
        env:
          POSTGRES_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
          POSTGRES_DB: fastapi_test   # creates this database automatically
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
          # Wait until postgres is actually ready before running tests
    
    steps:
      - name: Pull git repo
        uses: actions/checkout@v2
      
      - name: Install Python 3.9
        uses: actions/setup-python@v2
        with:
          python-version: "3.9"
      
      - name: Update pip
        run: python -m pip install --upgrade pip
      
      - name: Install all dependencies
        run: pip install -r requirements.txt
      
      - name: Run tests with pytest
        run: |
          pip install pytest
          pytest
  
  deploy:
    runs-on: ubuntu-latest
    needs: [build]    # Only run after 'build' succeeds
    # If 'build' fails (tests fail), 'deploy' is SKIPPED
    environment:
      name: production
    
    steps:
      - name: Pull git repo
        uses: actions/checkout@v2
      
      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{ secrets.HEROKU_API_KEY }}
          heroku_app_name: ${{ secrets.HEROKU_APP_NAME }}
          heroku_email: ${{ secrets.HEROKU_EMAIL }}
```

---

## Understanding `needs`

```yaml
deploy:
  needs: [build]
```

This makes `deploy` wait for `build` to complete successfully. If `build` fails (tests fail), `deploy` is automatically skipped — your broken code never reaches production.

Without `needs`, both jobs would run in parallel simultaneously. That would mean you're deploying at the same time as testing, which defeats the purpose.

---

## Services — Running a Database on the Runner

The runner is a fresh Ubuntu VM. It has no database. Your tests need a database.

```yaml
services:
  postgres:
    image: postgres
    env:
      POSTGRES_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}
      POSTGRES_DB: fastapi_test
    ports:
      - 5432:5432
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

This spins up a Docker container running PostgreSQL alongside the runner. The health check options make the runner wait until PostgreSQL is fully ready before running any steps — otherwise tests fail because the database isn't accepting connections yet.

Notice `POSTGRES_DB: fastapi_test` — this tells the Postgres container to automatically create a database named `fastapi_test` on startup. This matches what our test code connects to.

The instructor hits this issue first: no health check → tests run before Postgres is ready → connection errors → tests fail for the wrong reason.

---

## GitHub Secrets — Never Hardcode Credentials

In `alembic.ini` or your workflow files, you might be tempted to put:

```yaml
DATABASE_PASSWORD: password123
```

Don't. This gets committed to git. Anyone who sees your repo sees your password.

GitHub Secrets are encrypted values stored in GitHub that only the runner can access. They appear in logs as `***` (redacted).

### Setting Up Environments and Secrets

Go to your GitHub repo → Settings → Environments:

1. Create a **`testing`** environment
2. Add secrets for this environment:
   - `DATABASE_PASSWORD` = `password123`
   - `SECRET_KEY` = `your_secret_key`

3. Create a **`production`** environment
4. Add secrets:
   - `DATABASE_PASSWORD` = `your_prod_db_password`
   - `SECRET_KEY` = `your_prod_secret_key`
   - `HEROKU_API_KEY` = (from Heroku dashboard → Account Settings → API Key)
   - `HEROKU_APP_NAME` = `fast-api-sanjeev` (your Heroku app name)
   - `HEROKU_EMAIL` = `your@email.com`
   - `PROD_HOST` = your Ubuntu server's IP
   - `PROD_USERNAME` = `sanjeev` (your Ubuntu username)
   - `PROD_PASSWORD` = your Ubuntu user password

In the workflow, reference them with:

```yaml
${{ secrets.SECRET_NAME }}
```

The `environment: name: testing` on the job tells GitHub which environment's secrets to use.

---

## Deploying to Heroku via GitHub Actions

Instead of manually running `git push heroku main`, use this pre-built action:

```yaml
- name: Deploy to Heroku
  uses: akhileshns/heroku-deploy@v3.12.12
  with:
    heroku_api_key: ${{ secrets.HEROKU_API_KEY }}
    heroku_app_name: ${{ secrets.HEROKU_APP_NAME }}
    heroku_email: ${{ secrets.HEROKU_EMAIL }}
```

This action handles the heroku CLI login and git push for you.

---

## Deploying to Ubuntu Server via GitHub Actions

For the Ubuntu server, use the SSH remote command action:

```yaml
- name: Deploy to Ubuntu Server
  uses: appleboy/ssh-action@master
  with:
    host: ${{ secrets.PROD_HOST }}
    username: ${{ secrets.PROD_USERNAME }}
    password: ${{ secrets.PROD_PASSWORD }}
    script: |
      cd ~/app/src
      git pull
      echo ${{ secrets.PROD_PASSWORD }} | sudo -S systemctl restart api
```

The `echo password | sudo -S` pattern is needed because `sudo` normally prompts for a password interactively, but this runs in a non-interactive SSH session. The `-S` flag tells sudo to read the password from stdin instead of prompting.

**Instructor mistake and fix:** He initially runs the script without this `echo` trick and gets:

```
sudo: a terminal is required to read the password
```

Fix: add `echo ${{ secrets.PROD_PASSWORD }} | sudo -S systemctl restart api`

---

## Watching Your Workflow Run

After pushing:

1. Go to your GitHub repo → **Actions** tab
2. See your workflow listed — green checkmark = success, red X = failure
3. Click the run to see details
4. Expand each job (build, deploy) to see step-by-step output

If build fails, deploy shows as "skipped" — this confirms the dependency is working.

---

## Testing That Failures Stop Deployment

The instructor deliberately breaks a test to verify the pipeline works correctly:

```python
# Change 200 to something wrong
assert res.status_code == 201   # was 200
```

Push this. In GitHub Actions:
- `build` job → runs → test fails → red X
- `deploy` job → shows "skipped"

The broken code never reaches Heroku or the Ubuntu server. 

Fix the test, push again — both jobs go green, code deploys.

---

## The Complete Workflow Flow

```
Developer makes code changes
    ↓
git push to GitHub
    ↓
GitHub Actions triggers workflow
    ↓
[build job on ubuntu-latest runner]
  1. Pull code from GitHub
  2. Spin up PostgreSQL service container
  3. Install Python 3.9
  4. pip install requirements
  5. Run pytest (46 tests)
    ↓ if tests pass ↓    (if tests fail → stop, deploy skipped)
[deploy job on ubuntu-latest runner]
  1. Pull code
  2. Push to Heroku (auto-deploy) OR
     SSH to Ubuntu server and restart service
    ↓
Production updated with new code
```

The whole process happens automatically. You just push code.

---

## Optional: Building and Pushing Docker Images

The workflow can also build a Docker image and push to Docker Hub:

```yaml
- name: Login to Docker Hub
  uses: docker/login-action@v1
  with:
    username: ${{ secrets.DOCKER_HUB_USERNAME }}
    password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v1

- name: Build and push
  uses: docker/build-push-action@v2
  with:
    context: ./
    file: ./Dockerfile
    builder: ${{ steps.buildx.outputs.name }}
    push: true
    tags: ${{ secrets.DOCKER_HUB_USERNAME }}/fastapi:latest
    cache-from: type=local,src=/tmp/.buildx-cache
    cache-to: type=local,dest=/tmp/.buildx-cache-new,mode=max
```

The caching (`cache-from`/`cache-to`) avoids re-downloading base images on every run, which saves build time and GitHub Actions minutes.

The instructor notes: this is useful if you're deploying via Docker in production (you build the image here and production pulls it). For the simple Heroku and Ubuntu deployments we've been using, it's optional.

---

## Key Lessons from the Instructor's Live Mistakes

1. **YAML spacing kills you** — an extra space or missing indent breaks the entire workflow with cryptic errors. Use a YAML validator or the VS Code YAML extension.

2. **Missing `needs: [build]`** — without it, deploy runs in parallel with tests and can deploy broken code.

3. **No health check on postgres** — tests fail because they start before the database is ready. Always add the health check options.

4. **Hardcoded secrets** — never put passwords in the YAML file. Always use `${{ secrets.* }}`.

5. **`sudo` in SSH commands** — needs the `-S` flag and piped password. Regular `sudo systemctl restart api` fails non-interactively.

6. **Job `environment`** — must match the environment name in GitHub settings or secrets won't be found.
