# EpicBook Application Pipeline

Azure DevOps CI/CD pipeline that deploys the EpicBook full-stack Node.js bookstore application to an Azure VM using Ansible. This is Pipeline 2 of a dual-pipeline capstone deployment built as part of the DevOps Micro Internship (DMI) Cohort-2.

---

## Project Overview

This repository contains the EpicBook Node.js application source code and the Ansible configuration management code that deploys and configures it on the Azure VM provisioned by the Infrastructure Pipeline (Pipeline 1).

The pipeline is triggered on every push to the `main` branch. It downloads the SSH private key from Azure DevOps Secure Files, installs Ansible on the agent, and runs the Ansible playbook against the target VM.

---

## Architecture

```
Azure DevOps (theepicbook repo)
        |
        | git push to main
        v
Azure DevOps Pipeline (app pipeline)
        |
        | Downloads epicbook-key from Secure Files
        v
Ansible Playbook (runs on epicbook-agent-vm)
        |
        | SSH via epicbook-key to <VM_PUBLIC_IP>
        v
epicbook-vm (Ubuntu 22.04)
  ├── common role
  │     ├── apt update + install nginx, mysql-client, git, curl
  │     ├── Node.js 18 via NodeSource setup_18.x
  │     ├── PM2 installed globally via npm
  │     └── Nginx started and enabled
  ├── app role
  │     ├── Clone pravinmishraaws/theepicbook.git to /var/www/epicbook
  │     ├── npm install
  │     ├── config.json written from Jinja2 template (MySQL connection)
  │     ├── PM2 delete all (clean slate)
  │     ├── PM2 start server.js --name epicbook --cwd /var/www/epicbook
  │     ├── wait_for port 8080 (app health check)
  │     ├── Seed authors (parent table first)
  │     ├── Seed books (child table second)
  │     └── PM2 save
  └── nginx role
        ├── Write Nginx reverse proxy config (proxy_pass http://localhost:8080)
        ├── Symlink to sites-enabled
        ├── Remove default site
        ├── nginx -t (config test)
        └── systemctl restart nginx
```

---

## Repository Structure

```
theepicbook/
├── azure-pipelines.yml              # Azure DevOps pipeline definition
├── ansible/
│   ├── inventory.ini                # Target VM inventory
│   ├── playbook.yml                 # Main playbook (3 roles)
│   └── roles/
│       ├── common/
│       │   └── tasks/
│       │       └── main.yml         # System packages, Node.js, PM2, Nginx
│       ├── app/
│       │   ├── tasks/
│       │   │   └── main.yml         # App clone, config, PM2, seeding
│       │   └── templates/
│       │       └── config.json.j2   # MySQL connection template
│       └── nginx/
│           ├── tasks/
│           │   └── main.yml         # Nginx site config and restart
│           └── templates/
│               └── epicbook.conf.j2 # Nginx reverse proxy config
├── config/                          # App config directory
├── db/
│   ├── author_seed.sql              # Authors seed data
│   └── books_seed.sql               # Books seed data
├── models/                          # Sequelize ORM models
├── routes/                          # Express route handlers
├── views/                           # EJS templates
├── public/                          # Static assets
├── server.js                        # App entry point (port 8080)
└── README.md
```

---

## Pipeline Definition

**File:** `azure-pipelines.yml`

```yaml
trigger:
- main

pool:
  name: epicbook-pool

steps:
- task: DownloadSecureFile@1
  name: sshKey
  inputs:
    secureFile: 'epicbook-key'

- script: |
    cp $(sshKey.secureFilePath) /tmp/epicbook-key
    chmod 600 /tmp/epicbook-key
  displayName: 'Set SSH Key Permissions'

- script: |
    sudo apt-get install -y ansible
  displayName: 'Install Ansible'

- script: |
    cd ansible
    ansible-playbook -i inventory.ini playbook.yml -vvv
  displayName: 'Run Ansible Playbook'
  env:
    MYSQL_FQDN: $(MYSQL_FQDN)
    MYSQL_USER: $(MYSQL_USER)
    MYSQL_PASSWORD: $(MYSQL_PASSWORD)
    MYSQL_DB: $(MYSQL_DB)
```

---

## Ansible Playbook

**File:** `ansible/playbook.yml`

```yaml
---
- name: Deploy EpicBook Application
  hosts: epicbook
  become: true
  vars:
    mysql_fqdn: "{{ lookup('env', 'MYSQL_FQDN') }}"
    mysql_user: "{{ lookup('env', 'MYSQL_USER') }}"
    mysql_password: "{{ lookup('env', 'MYSQL_PASSWORD') }}"
    mysql_db: "{{ lookup('env', 'MYSQL_DB') }}"
  roles:
    - common
    - app
    - nginx
```

The playbook reads MySQL connection details from environment variables injected by the pipeline, not hardcoded values.

---

## Ansible Inventory

**File:** `ansible/inventory.ini`

```ini
[epicbook]
<VM_PUBLIC_IP> ansible_user=<VM_ADMIN_USERNAME> ansible_ssh_private_key_file=/tmp/epicbook-key ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

The VM IP comes from the Terraform output of the Infrastructure Pipeline. The SSH key is downloaded from Azure DevOps Secure Files at pipeline runtime.

---

## Ansible Roles

### common role

Runs system-level setup on the VM:

- Updates the apt cache
- Installs `nginx`, `mysql-client`, `git`, `curl`
- Adds the NodeSource repository for Node.js 18
- Installs Node.js 18 via apt
- Installs PM2 globally via `npm install -g pm2`
- Ensures Nginx is started and enabled

### app role

Deploys and starts the application:

- Clones `https://github.com/pravinmishraaws/theepicbook.git` to `/var/www/epicbook` with `force: true` to handle local modifications
- Runs `npm install` in the app directory
- Writes `config.json` from the Jinja2 template using MySQL environment variables
- Stops any existing PM2 processes (`pm2 delete all || true`)
- Starts the app: `pm2 start server.js --name epicbook --cwd /var/www/epicbook`
- Waits for the app to be listening on **port 8080** (not 3000)
- Seeds authors first (parent table due to foreign key constraint)
- Seeds books second (child table references `AuthorId`)
- Saves the PM2 process list

### nginx role

Configures Nginx as a reverse proxy:

- Writes the Nginx site config to `/etc/nginx/sites-available/epicbook`
- Creates a symlink in `sites-enabled`
- Removes the default Nginx site
- Runs `nginx -t` to validate the configuration
- Restarts Nginx via systemd

---

## MySQL Connection Template

**File:** `ansible/roles/app/templates/config.json.j2`

```json
{
  "production": {
    "username": "{{ mysql_user }}",
    "password": "{{ mysql_password }}",
    "database": "{{ mysql_db }}",
    "host": "{{ mysql_fqdn }}",
    "dialect": "mysql",
    "dialectOptions": {
      "ssl": {
        "require": true,
        "rejectUnauthorized": false
      }
    }
  }
}
```

Azure MySQL Flexible Server requires SSL connections. The `dialectOptions` block enables SSL without rejecting self-signed certificates.

**Critical note:** The MySQL username for Azure Flexible Server is a plain username with no server suffix. Do not append `@servername` to the username. Using the `@servername` format causes authentication failures.

---

## Nginx Reverse Proxy Config

**File:** `ansible/roles/nginx/templates/epicbook.conf.j2`

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Critical note:** The proxy target must be `http://localhost:8080`, not port 3000. EpicBook listens on port 8080.

---

## Pipeline Variables

The following variables must be configured in Azure DevOps under Pipeline > Variables:

| Variable | Type | Description |
|---|---|---|
| `MYSQL_PASSWORD` | Secret | MySQL admin password (store in Azure DevOps as a secret variable) |

The following are set as permanent (non-secret) pipeline variables:

| Variable | Value | Description |
|---|---|---|
| `MYSQL_FQDN` | `<MYSQL_SERVER_NAME>.mysql.database.azure.com` | MySQL server hostname from Terraform output |
| `MYSQL_USER` | `<MYSQL_ADMIN_USERNAME>` | MySQL admin username |
| `MYSQL_DB` | `<MYSQL_DB_NAME>` | Target database name |

---

## Secure Files

The SSH private key `epicbook-key` must be uploaded to Azure DevOps Library > Secure Files before running the pipeline. The pipeline downloads it at runtime using the `DownloadSecureFile@1` task.

To generate the key pair:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/epicbook-key -N ""
```

The public key (`epicbook-key.pub`) content is passed to the Infrastructure Pipeline as `TF_VAR_ssh_public_key` to be injected into the Azure VM at provisioning time.

---

## Key Debugging Notes

### App Port is 8080, Not 3000

EpicBook's `server.js` starts on port 8080. Using `wait_for: port: 3000` causes the pipeline to time out even when the app is running correctly. This was confirmed by checking PM2 logs directly on the VM:

```
App listening on PORT 8080
```

Both the `wait_for` task and the Nginx `proxy_pass` directive must reference port 8080.

### Seeding Order Matters

The `Author` and `Book` tables have a foreign key relationship. Authors must be seeded before books. Seeding in the wrong order causes a foreign key constraint violation.

### Sequelize Creates Tables Automatically

The app uses Sequelize's `sync()` method, which auto-creates all tables on startup. The app must be started and confirmed running (port 8080 open) before seeding runs. If seeding runs before `sync()` completes, the tables do not exist yet.

### PM2 Must Use --cwd Flag

Starting PM2 without `--cwd /var/www/epicbook` causes view path resolution failures at runtime. Always pass the working directory explicitly.

### Azure MySQL Username Format

Azure MySQL Flexible Server accepts plain usernames. Do not append `@servername` to the username even though older Azure MySQL (Single Server) required it.

---

## Final Pipeline Run Result

```
PLAY RECAP
<VM_PUBLIC_IP> : ok=21  changed=15  unreachable=0  failed=0  skipped=0
```

21 tasks completed. 0 failures. EpicBook live with books loaded and cart/checkout working.

---

## Related Repository

**Infra Pipeline:** [epicbook-dual-pipeline-infra](https://github.com/MustaphaCloud/epicbook-dual-pipeline-infra)

Provisions the Azure VM and MySQL Flexible Server that this pipeline deploys to.

---

## Part of DMI Cohort-2

Built as Assignment 4 (Capstone) of the DevOps Micro Internship led by Pravin Mishra.

Community: https://lnkd.in/eg8dbRrM

**GitHub:** [MustaphaCloud](https://github.com/MustaphaCloud)