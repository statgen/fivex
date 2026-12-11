# FiveX deployment on Arbutus

## Architecture

The application is deployed on a private Ubuntu 24.04
virtual machine behind a shared Nginx reverse proxy.

Internet (HTTPS)
    |
Shared reverse proxy
    |
Private network (HTTP)
    |
FiveX VM
    |-- Nginx: port 80
    |-- Vue.js static frontend
    |-- Gunicorn: 127.0.0.1:8877
    |-- Flask API
    `-- Local eQTL data

## Recommended VM configuration

- Ubuntu 24.04 LTS
- 2 vCPUs
- 3 GB RAM
- 30 GB storage
- No public IP required

## 1. System dependencies

```bash
sudo apt update
sudo apt upgrade
sudo apt install git curl build-essential \
    python3-dev python3-venv python3-pip nginx
```

## 2. Clone the repository

```bash
sudo mkdir -p /opt/fivex
sudo chown ubuntu:ubuntu /opt/fivex
git clone https://github.com/HussinLab/fivex_eQTL.git /opt/fivex
cd /opt/fivex
```

Select the deployment branch if it has not yet been merged.

## 3. Python environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements/prod.txt
pip check
```

## 4. Data and environment

The eQTL datasets must be obtained separately.

Store the extracted data under:

```text
/data/fivex/data/
```

Create a local `.env` file containing:

```text
SECRET_KEY=<generated-secret-key>
FIVEX_DATA_DIR=/data/fivex/data/
SENTRY_DSN=
```

Generate a secret key with:

```bash
openssl rand -hex 32
```

The `.env` file and datasets must never be committed to Git.

## 5. Frontend compilation

Install NVM before running the following commands:

```bash
nvm install
nvm use
npm ci --include=dev
npm run build
```

The Node.js version is specified in `.nvmrc`.

The local d3-color security patch is automatically applied
by patch-package during npm installation.

## 6. Install the frontend

```bash
sudo mkdir -p /var/www/fivex
sudo cp -a dist/. /var/www/fivex/
```

## 7. Configure Gunicorn

```bash
sudo cp deploy/arbutus/fivex.service \
    /etc/systemd/system/fivex.service

sudo systemctl daemon-reload
sudo systemctl enable --now fivex
sudo systemctl status fivex
```

## 8. Configure Nginx

```bash
sudo cp deploy/arbutu
