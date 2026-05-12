# Chapter 14: Deploying to an Ubuntu Server

## What This Covers

This deployment method is more work than Heroku but gives you full control. The steps are **identical regardless of where you run the Ubuntu server**: AWS, GCP, Azure, DigitalOcean, a Raspberry Pi, or even VirtualBox on your local machine.

The instructor uses DigitalOcean because it costs a flat $5/month and has no surprise billing. The steps are the same on any provider — you just need a fresh Ubuntu 20.04 VM with a public IP address.

---

## Create an Ubuntu VM (DigitalOcean Example)

1. Log in to DigitalOcean → **Get Started with a Droplet**
2. Select **Ubuntu 20.04**
3. CPU: Regular Intel with SSD → cheapest option ($5/month)
4. Pick a datacenter close to you
5. Authentication: **Password** (simpler for beginners; SSH keys are better for production)
6. Set a strong password — DigitalOcean has strict requirements, you may need a few tries
7. Hostname: `ubuntu-fastapi` (or anything)
8. Click **Create Droplet**

Once it's created, you'll see a public IP address. That's what you'll SSH into.

---

## Connect to the Server

Open your terminal:

```bash
ssh root@YOUR_SERVER_IP
```

First time connecting, you'll see a fingerprint warning — type `yes`.

Enter the password you set. You're now logged in as the `root` user of your Ubuntu server.

First thing — always update packages on a fresh server:

```bash
sudo apt update && sudo apt upgrade -y
```

The `-y` flag auto-confirms prompts so you don't have to keep hitting Enter. This takes a few minutes. If a popup appears asking about configuration files, you can select "keep the local version" — it doesn't matter for our purposes.

---

## Check Python Version

```bash
python3 --version
# Python 3.8.10 (or similar)
```

Note: `python` (without the 3) might not exist or might point to Python 2. Always use `python3`.

---

## Install pip and virtualenv

```bash
# Check if pip is installed
pip3 --version
# If not installed:
sudo apt install python3-pip -y

# Install virtualenv
sudo pip3 install virtualenv
```

---

## Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
```

After installation, check the psql version:

```bash
psql --version
```

---

## Connect to PostgreSQL and Set a Password

PostgreSQL installation creates a system user called `postgres`. You need to become that user to access the database:

```bash
psql -U postgres
```

This will fail with "peer authentication failed" — which is confusing. Here's why:

**Peer authentication** means PostgreSQL checks who you're logged into the OS as. You're logged in as `root`, but you're trying to connect as `postgres`. They don't match → rejected.

Switch to the postgres OS user first:

```bash
su - postgres
```

Now run:

```bash
psql -U postgres
```

You're in the PostgreSQL prompt. Set a password for the postgres user:

```bash
\password postgres
```

Enter a new password. Exit:

```bash
\q
```

Exit back to root:

```bash
exit
```

---

## Configure PostgreSQL to Accept Password Authentication

The default peer authentication is fine for local CLI use, but we want to be able to connect with a password (for pgAdmin remote access and for your app). Edit the PostgreSQL configuration files:

```bash
sudo vi /etc/postgresql/12/main/postgresql.conf
```

(The `12` matches your PostgreSQL version. Use `14` or whatever you installed.)

Find the line:
```
#listen_addresses = 'localhost'
```

Uncomment it and change to:
```
listen_addresses = '*'
```

This allows connections from any IP address. In production, you'd restrict this to specific IPs, but `*` is fine for learning.

Save and exit (in vi: press Escape, type `:wq`, press Enter).

Now edit the client authentication file:

```bash
sudo vi /etc/postgresql/12/main/pg_hba.conf
```

Find the lines near the bottom that say:
```
local   all   postgres   peer
local   all   all        peer
```

Change `peer` to `md5` on both lines:
```
local   all   postgres   md5
local   all   all        md5
```

Also find the host lines and make sure IPv4 accepts connections from anywhere:
```
host  all  all  0.0.0.0/0  md5
host  all  all  ::/0       md5
```

Save, exit, then restart PostgreSQL for the changes to take effect:

```bash
sudo systemctl restart postgresql
```

Now test with password:

```bash
psql -U postgres
```

This time you'll be prompted for a password. Enter it. If it works, you're done.

---

## Create the Application Database

While logged into psql:

```sql
CREATE DATABASE fastapi;
\q
```

---

## Create a Non-Root User

Running your application as `root` is bad practice — if the app gets compromised, the attacker has root access to your server. Create a regular user:

```bash
adduser sanjeev   # replace with whatever username you want
```

Follow the prompts (set a password, skip the other fields).

Give the user sudo access:

```bash
usermod -aG sudo sanjeev
```

From now on, log in as this user instead of root:

```bash
su - sanjeev
```

Or SSH directly: `ssh sanjeev@YOUR_SERVER_IP`

---

## Set Up the Application Directory

```bash
cd ~                        # go to home directory
mkdir app                   # create app folder
cd app
virtualenv venv             # create virtual environment
source venv/bin/activate    # activate it
mkdir src                   # source code folder
cd src
```

Clone your GitHub repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO . 
```

The `.` at the end clones into the current directory instead of creating a subfolder.

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

If you hit an error about `libpq-fe.h` missing:

```bash
deactivate
sudo apt install libpq-dev -y
source ~/app/venv/bin/activate
pip install -r requirements.txt
```

This is a known issue — `psycopg2` needs the PostgreSQL development headers to build. Install them and retry.

You may also need:

```bash
pip install uvloop httptools
```

These are performance libraries for uvicorn. If you get errors when starting the server, these are often the cause.

---

## Set Environment Variables

Create a `.env` file in your home directory (not the app directory — keeps it separate from your code):

```bash
cd ~
nano .env
```

Paste your environment variables in the same format as your local `.env`:

```
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_PASSWORD=your_postgres_password
DATABASE_NAME=fastapi
DATABASE_USERNAME=postgres
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

Save (Ctrl+X → Y → Enter in nano).

Load them:

```bash
set -o allexport; source ~/.env; set +o allexport
```

This loads everything from the `.env` file as environment variables. Verify:

```bash
printenv | grep DATABASE
```

You should see your database variables.

**Make variables persist across reboots:**

```bash
nano ~/.profile
```

Add this at the very bottom:

```bash
set -o allexport; source /home/sanjeev/.env; set +o allexport
```

Replace `sanjeev` with your username. Now every time you log in, your environment variables are loaded automatically.

Test: log out, log back in, run `printenv | grep DATABASE` — variables should still be there.

---

## Run Alembic Migrations

```bash
cd ~/app/src
alembic upgrade head
```

This creates all your tables. Check in pgAdmin if you want to verify.

---

## Start the App

Try starting the app manually:

```bash
cd ~/app/src
gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000
```

Breaking this down:
- `gunicorn` — production process manager (install: `pip install gunicorn`)
- `-w 4` — 4 worker processes
- `-k uvicorn.workers.UvicornWorker` — use uvicorn's async worker type (required for FastAPI/ASGI)
- `app.main:app` — same as always
- `--bind 0.0.0.0:8000` — listen on all interfaces, port 8000

If you get an error about `uvloop`, install it: `pip install uvloop httptools`

Test in your browser: `http://YOUR_SERVER_IP:8000` — you should see the API response.

---

## Create a systemd Service

Right now the app only runs while you're in the terminal. If you close the terminal, it stops. If the server reboots, it doesn't start. You need a **systemd service** — a daemon that runs in the background and restarts automatically.

Create a service file:

```bash
sudo nano /etc/systemd/system/api.service
```

Paste this (update paths and username to match yours):

```ini
[Unit]
Description=gunicorn instance to serve fastapi application
After=network.target

[Service]
User=sanjeev
Group=sanjeev
WorkingDirectory=/home/sanjeev/app/src
Environment="PATH=/home/sanjeev/app/venv/bin"
EnvironmentFile=/home/sanjeev/.env
ExecStart=/home/sanjeev/app/venv/bin/gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000

[Install]
WantedBy=multi-user.target
```

Key things to note:
- `User` and `Group` are your non-root username — the service runs as this user, not root
- `WorkingDirectory` is where your code lives
- `Environment="PATH=..."` tells systemd where your virtualenv's executables are
- `EnvironmentFile` loads your `.env` file (this fixes the "environment variables not found" issue we ran into)
- `ExecStart` is the full path to gunicorn inside your virtualenv

**Important: The instructor ran into the issue** where the service failed with environment variable errors even though the variables were set in `~/.profile`. That's because systemd services don't source user profiles. The fix is the `EnvironmentFile=/home/sanjeev/.env` line — it loads the `.env` file directly.

Start and enable the service:

```bash
sudo systemctl start api
sudo systemctl status api    # should show "active (running)"
sudo systemctl enable api    # start automatically on reboot
```

If the status shows "failed", check `sudo journalctl -u api` for detailed error logs.

After enabling, verify it auto-starts: `sudo reboot`, wait a minute, SSH back in, run `sudo systemctl status api` — it should be running.

---

## Set Up Nginx as a Reverse Proxy

Right now requests go directly to port 8000. Production apps should use port 80 (HTTP) and 443 (HTTPS). Nginx sits in front of your app and handles this.

Install Nginx:

```bash
sudo apt install nginx -y
sudo systemctl start nginx
```

Visit `http://YOUR_SERVER_IP` (no port number) — you should see the Nginx welcome page.

Configure Nginx as a proxy to your app:

```bash
sudo nano /etc/nginx/sites-available/default
```

Find the `location /` block and replace it with:

```nginx
location / {
    proxy_pass http://localhost:8000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```

This tells Nginx: "Forward all requests to my gunicorn app running on port 8000."

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Now visit `http://YOUR_SERVER_IP` — no port number needed. Your API responds. Port 80 is the standard HTTP port, so you don't have to specify it.

---

## Set Up SSL / HTTPS with Let's Encrypt

**This requires a domain name.** If you don't have one, you can skip HTTPS for now. The instructor buys a `.xyz` domain from Namecheap (they're about $1/year — cheapest option just for learning).

**Point your domain to DigitalOcean:**

1. In your domain registrar (Namecheap, etc.), set name servers to:
   - `ns1.digitalocean.com`
   - `ns2.digitalocean.com`
   - `ns3.digitalocean.com`

2. In DigitalOcean → Networking → Domains, add your domain
3. Create an A record: `@` pointing to your droplet's IP
4. Create a CNAME record: `www` pointing to `@`

DNS propagation takes 10-60 minutes. After that, `http://yourdomain.xyz` should reach your API.

**Install and run Certbot:**

```bash
sudo snap install certbot --classic
sudo certbot --nginx -d yourdomain.xyz -d www.yourdomain.xyz
```

Certbot asks for:
- Your email (for renewal notices)
- Agreement to terms of service
- Whether to share your email with EFF (optional)
- Which domains to configure (enter both)

Certbot automatically reconfigures your Nginx config to add SSL, redirects HTTP to HTTPS, and sets up auto-renewal.

After this:
- `https://yourdomain.xyz` — works with HTTPS
- `http://yourdomain.xyz` — automatically redirects to HTTPS
- There's a lock icon in the browser 🔒

---

## Set Up the Firewall

Allow only the traffic you need:

```bash
sudo ufw allow http      # port 80
sudo ufw allow https     # port 443
sudo ufw allow ssh       # port 22 (so you can still log in!)
sudo ufw allow 5432      # optional: PostgreSQL (if you want pgAdmin remote access)
sudo ufw enable
sudo ufw status
```

**Never enable the firewall without allowing SSH first** — if you block port 22, you'll be locked out of your server permanently.

After enabling, everything else is blocked. Your API is only accessible on HTTP (80) and HTTPS (443).

---

## Pushing Updates to the Ubuntu Server

When you make code changes:

1. On your local machine: `git push origin main`
2. On the server:
   ```bash
   cd ~/app/src
   git pull
   sudo systemctl restart api
   ```

If you changed database schema (new Alembic revision):

```bash
cd ~/app/src
git pull
alembic upgrade head
sudo systemctl restart api
```

That's the manual deployment process. In Chapter 15 we automate all of this with a CI/CD pipeline.

---

## Summary of What's Running

After full setup, your server has:

| Service | Role |
|---------|------|
| PostgreSQL | Database, running on port 5432 |
| Gunicorn + Uvicorn | App server, running on port 8000 (internally) |
| Nginx | Reverse proxy on ports 80/443, forwards to port 8000 |
| Systemd `api.service` | Keeps gunicorn running, restarts on reboot |
| UFW | Firewall, only allows 22/80/443/5432 |
| Certbot + Let's Encrypt | SSL certificates, auto-renewed |
