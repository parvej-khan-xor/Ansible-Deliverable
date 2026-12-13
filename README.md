# Ansible Three-Tier Learning Lab

This repository is a hands-on Ansible learning lab built gradually through
real tasks, checks, and troubleshooting. Its capstone deploys a three-tier
application with Nginx, Flask/Gunicorn, and PostgreSQL.

## Current status

The three-tier capstone is deployed and verified. The `web` role configures
Nginx, the `application` role deploys Flask with Gunicorn, and the `database`
role configures PostgreSQL. The combined playbook completed successfully with
`changed=0` after the individual tiers had been deployed.

## The Ansible mental model

Ansible runs on a **control node** and connects to **managed nodes** over SSH:

```text
                      SSH / Ansible
Control node  ───────────────────────────────────────────▶  web1, app1, db1
  inventory, playbooks, roles
```

```text
Client ──HTTP :80──▶ web1 (Nginx) ──HTTP :8000──▶ app1 (Flask + Gunicorn)
                                                    │
                                                    └──TCP :5432──▶ db1 (PostgreSQL)

web1 :8080 serves the static learning page.
```

The `/health` endpoint checks the app-to-database connection with a read-only
`SELECT 1` query.

The flow is:

1. The **inventory** tells Ansible which machines exist and how to connect.
2. The **playbook** describes what should be true on selected machines.
3. Ansible connects over SSH and runs the playbook's tasks in order.
4. Modules make changes, and Ansible reports whether each task changed anything.

Think of it as: **inventory = where and how; playbook = what to do.**

## Project structure

```text
ansible-three-tier-lab/
├── .gitignore
├── ansible.cfg
├── requirements.yml
├── inventory/
│   ├── hosts.ini                 # local inventory; do not publish machine-specific values
│   ├── hosts.ini.example         # safe template for setting up a local inventory
│   ├── group_vars/
│   │   ├── app/main.yml
│   │   ├── database/main.yml
│   │   ├── database/vault.yml
│   │   └── web.yml
│   └── host_vars/
│       └── web1.yml
├── playbooks/
│   ├── deploy-three-tier.yml
│   ├── deploy-database.yml
│   ├── deploy-application.yml
│   ├── deploy-web-role.yml
│   ├── directory.yml
│   ├── facts.yml
│   ├── loop.yml
│   ├── nginx-handler.yml
│   ├── site.yml
│   ├── webserver.yml
│   └── templates/
│       ├── index.html.j2
│       └── lab-site.conf.j2
├── roles/
│   ├── application/{defaults,files,handlers,meta,tasks,templates,tests,vars}/
│   ├── database/{defaults,files,handlers,meta,tasks,templates,tests,vars}/
│   └── web/{defaults,files,handlers,meta,tasks,templates,tests,vars}/
└── README.md
```

### What the important files are for

| Path | Why it exists |
|---|---|
| `.gitignore` | Keeps the real machine-specific inventory and Ansible retry files out of source control. |
| `ansible.cfg` | Sets the project inventory and role search path so commands work from the project directory. |
| `requirements.yml` | Lists the `community.postgresql` collection needed by database tasks. |
| `inventory/hosts.ini` | Local host aliases, addresses, SSH users, and private-key paths. Do not publish this local file. |
| `inventory/hosts.ini.example` | Safe starter inventory with documentation-only addresses. Copy and edit it locally. |
| `inventory/group_vars/` | Keeps settings with the group they configure: web, app, or database. |
| `inventory/group_vars/database/vault.yml` | Holds the encrypted PostgreSQL password; the Vault password is kept separately. |
| `inventory/host_vars/web1.yml` | Shows how to set a value for one specific inventory host. |
| `playbooks/deploy-three-tier.yml` | Runs the database, app, and web roles in deployment order. |
| `playbooks/deploy-{database,application,web-role}.yml` | Lets each tier be deployed or learned independently. |
| `playbooks/{facts,directory,loop,site,webserver,nginx-handler}.yml` | Small exercises used to learn facts, modules, loops, templates, and handlers. |
| `roles/*/tasks/main.yml` | Ordered instructions for configuring that tier. |
| `roles/*/defaults/main.yml` | Reusable default values that inventory or play variables can override. |
| `roles/*/handlers/main.yml` | Service actions that run only after notified changes. |
| `roles/*/vars/main.yml` | Higher-precedence role variables; keep values here only when they should be difficult to override. |
| `roles/*/files/` | Static files copied without Jinja rendering; currently unused. |
| `roles/*/meta/` | Role metadata and dependencies; generated scaffolding in this lab. |
| `roles/*/tests/` | Generated example test scaffolding; not currently used. |
| `roles/*/README.md` | Role-specific generated notes and metadata guidance. |
| `roles/application/templates/app.py.j2` | Flask routes for the running message and database health check. |
| `roles/application/templates/application.env.j2` | Renders DB connection settings for systemd; the deployed file is mode `0600`. |
| `roles/application/templates/three-tier-app.service.j2` | Defines how systemd runs Gunicorn as the dedicated app user. |
| `roles/{application,web}/templates/` | Jinja templates rendered for app code, systemd, the web page, and Nginx configuration. |

### Inventory and variables

- `inventory/hosts.ini` is the local static inventory. It has `[web]`, `[app]`,
  and `[database]` groups with the aliases `web1`, `app1`, and `db1`.
- Each host entry has its address, SSH username, and private-key path. Keep
  machine-specific inventory values out of a public repository; use
  `inventory/hosts.ini.example` as a template.
- `inventory/group_vars/web.yml` contains Nginx settings, including the
  application backend address.
- `inventory/group_vars/app/main.yml` contains the app's database connection
  settings. It references the database host's inventory variables and the
  existing Vault-encrypted password rather than duplicating the password.
- `inventory/group_vars/database/main.yml` contains PostgreSQL configuration
  and non-secret database settings.
- `inventory/group_vars/database/vault.yml` contains the encrypted PostgreSQL
  password. Ansible decrypts it at runtime when given the Vault password.
- `inventory/host_vars/web1.yml` contains values for only the inventory host
  named `web1`. Host-specific values override group values in this lab.
- `group_vars/all.yml`, if added, applies variables to every inventory host.
- Extra variables passed with `-e` are one-time command-line values and have
  higher precedence than these inventory variables for that run.

Ansible matches the variable filename to the inventory name:

```text
[web] in hosts.ini         -> group_vars/web.yml
[app] in hosts.ini         -> group_vars/app/
[database] in hosts.ini    -> group_vars/database/
web1 in hosts.ini          -> host_vars/web1.yml
all inventory hosts        -> group_vars/all.yml
```

The VM address can change if it is assigned dynamically. If it changes, update
`ansible_host` in `inventory/hosts.ini`. The SSH key path must also match the
location of the private key on the control node.

Use the local inventory as the source of truth; bridged VM addresses can
change. Do not publish real addresses, usernames, or private-key paths.

### Playbooks and templates

- `playbooks/facts.yml` gathers host facts and displays the operating-system
  distribution and version.
- `playbooks/directory.yml` practices the `file` module by ensuring a directory
  exists under `/tmp`.
- `playbooks/loop.yml` practices `loop` by creating several directories with
  one task.
- `playbooks/webserver.yml` installs Nginx with the `apt` module and starts and
  enables the service.
- `playbooks/site.yml` ensures the Nginx document root exists, renders the
  HTML template there, displays facts, and demonstrates a `when` condition.
- `playbooks/nginx-handler.yml` installs a second Nginx configuration on port
  `8080`, validates the configuration, and reloads Nginx using a handler when
  the configuration changes. This is a standalone practice playbook.
- `playbooks/deploy-web-role.yml`, `playbooks/deploy-application.yml`, and
  `playbooks/deploy-database.yml` run each tier's role independently.
- `playbooks/deploy-three-tier.yml` deploys the database, application, and web
  roles in order.
- `playbooks/templates/index.html.j2` is the HTML source template. Ansible
  replaces its Jinja expressions with variables and facts before writing the
  finished page to the VM. It is retained as a learning example; the role has
  its own copy under `roles/web/templates/`.
- `playbooks/templates/lab-site.conf.j2` is the Nginx server configuration
  template used by the standalone handler exercise. The role also has its own
  copy under `roles/web/templates/`.

## Ansible configuration and the web role

### `ansible.cfg`

The project-root `ansible.cfg` contains:

```ini
[defaults]
inventory = ./inventory/hosts.ini
roles_path = ./roles
```

Ansible automatically reads this file when commands are run from the project
directory. It supplies the default inventory (so `-i` is optional) and tells
Ansible where to find project roles. The explicit `-i inventory/hosts.ini`
commands elsewhere in this guide still work.

### Why use a role?

A role is a reusable, organized package of tasks and related files for one
responsibility. This project has separate `web`, `application`, and `database`
roles. They can be deployed separately for learning or together through
`playbooks/deploy-three-tier.yml`.

The roles were scaffolded with `ansible-galaxy role init`. Their main
responsibilities are:

| Role | Responsibility |
|---|---|
| `roles/database/` | Installs PostgreSQL and its driver, configures listening and host-based access, and creates the application database and user. A handler restarts PostgreSQL when its configuration changes. |
| `roles/application/` | Installs Flask, Gunicorn, and the PostgreSQL driver; creates a non-login service account; deploys the Flask app and protected environment file; manages the systemd service. |
| `roles/web/` | Installs and configures Nginx, removes the default site, proxies port `80` to the application tier, and preserves the static learning page on port `8080`. |

Each role follows Ansible's standard structure. `tasks/main.yml` contains
ordered tasks, `handlers/main.yml` contains notified service actions,
`templates/` contains Jinja templates, and `defaults/main.yml` contains
overridable role defaults.

The web role notifies `Reload Nginx` when its Nginx configuration changes. It
validates the configuration with `nginx -t` before the handler reloads the
service. The application role similarly restarts its systemd service when its
templates change. The database role restarts PostgreSQL when its configuration
changes.

The role is called from `playbooks/deploy-web-role.yml`:

```yaml
---
- name: Deploy the web tier using its role
  hosts: web
  become: true
  gather_facts: true
  roles:
    - web
```

`hosts` selects the inventory group, `become` allows administrator-level
configuration, and `roles: - web` tells Ansible to run the role's
`tasks/main.yml` and make its handlers available. The combined playbook uses
three plays so PostgreSQL is prepared before the app and Nginx tiers.

### What the role tasks do

The task names are intended to read like a checklist.

**Database role**

1. `Install PostgreSQL and its Python driver` installs PostgreSQL, psycopg2,
   and ACL support needed for privilege escalation to the `postgres` user.
2. `Start and enable PostgreSQL` starts the service now and at boot.
3. `Configure PostgreSQL listening addresses` allows PostgreSQL to listen on
   the database host's address; it notifies the restart handler if changed.
4. `Allow app1 to connect to its database` adds a `pg_hba.conf` rule limited
   to app1's address and SCRAM password authentication.
5. `Create the application database user` creates/updates the DB login using
   the Vault password. `no_log` prevents the secret from being printed.
6. `Create the application database` creates the DB and assigns its owner.

**Application role**

1. `Install application packages` installs Flask, Gunicorn, and psycopg2.
2. `Create application system group` and `Create application system user`
   create a dedicated non-login service identity.
3. `Create application directory` prepares the directory owned by that user.
4. `Deploy Flask application` renders the app with `/` and `/health` routes.
5. `Deploy database environment file` writes DB settings with mode `0600`;
   `no_log` keeps the password out of Ansible output.
6. `Deploy systemd service unit` defines how Gunicorn runs as the app user.
7. `Apply pending application service changes` flushes the restart handler so
   systemd loads a new unit before the next task.
8. `Enable and start application service` ensures the app runs now and at boot.

**Web role**

1. `Install Nginx` ensures the package is present.
2. `Disable the default Nginx site` removes the default port-80 server block to
   avoid a conflict with the proxy.
3. `Ensure the website directory exists` prepares Nginx's static document root.
4. `Deploy the home page from its template` renders the learning page.
5. `Install the lab Nginx configuration` installs the port-80 proxy and
   port-8080 static site; it notifies the reload handler if changed.
6. `Validate the Nginx configuration` runs `nginx -t` before a reload.
7. `Start and enable Nginx` ensures the service runs now and at boot.

## Important terms in simple words

| Term | Meaning in this lab |
|---|---|
| Control node | Your Ubuntu WSL environment, where you run Ansible. |
| Managed node | The Ubuntu VM Ansible configures. |
| Inventory | The list of hosts, groups, and connection information. |
| Playbook | A YAML file containing instructions for hosts. |
| Play | One section of a playbook that targets a set of hosts. |
| Task | One named instruction within a play. |
| Module | An Ansible tool used by a task, such as `file`, `apt`, or `template`. |
| Facts | Information Ansible gathers about a host, such as its operating system. |
| Variable | A named value that can be reused, such as `site_title`. |
| Template | A file containing Jinja placeholders like `{{ site_title }}`. |
| `become` | Run tasks with elevated privileges on the managed host, usually via `sudo`. |
| Handler | A task that runs only after another changed task notifies it. Often used to reload a service. |
| Role | A reusable folder structure containing tasks and optional handlers, templates, files, and variables. |
| Idempotency | Running the same playbook again leaves an already-correct system unchanged. |
| Ad hoc command | A one-time Ansible command rather than a saved playbook. |

YAML uses indentation to show which values belong together. Use spaces, not
tabs, and keep indentation consistent. A list item begins with `-`.

## Prerequisites and SSH

The control node needs Ansible and an SSH client. The managed VM needs SSH
server access, a Python interpreter for most Ansible modules, and a user that
can use `sudo` for administrator tasks.

This lab uses an SSH key stored on the WSL control node. The public key is
installed on the VM; the private key stays on the control node. Do not copy the
private key into this repository or share it.

To check the connection from the project directory:

```bash
ansible all -m ansible.builtin.ping
```

Ansible's `ping` module is not an ICMP network ping. It checks that Ansible can
connect and run a small task on the managed host. A successful result includes
`"ping": "pong"`.

To establish passwordless SSH, generate a key on the control node if needed,
install its public key for each managed host, then verify the private-key
connection:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_lab_ed25519
ssh-copy-id -i ~/.ssh/ansible_lab_ed25519.pub ansible_user@host_address
ssh -i ~/.ssh/ansible_lab_ed25519 ansible_user@host_address
```

Replace `ansible_user` and `host_address` with the values for each host. Never
copy the private key into the repository.

## Running the lab

Run commands from the project directory in WSL:

```bash
cd ~/ansible-three-tier-lab
```

For a fresh clone, first create a local inventory and edit it with the real
host addresses, SSH usernames, and private-key path:

```bash
cp inventory/hosts.ini.example inventory/hosts.ini
```

Because `ansible.cfg` is in this directory, the inventory and role path are
loaded automatically. The examples below still include `-i` in several
commands to reinforce how an inventory can be selected explicitly.

### 1. Check and gather facts

```bash
ansible-playbook --syntax-check -i inventory/hosts.ini playbooks/facts.yml
ansible-playbook -i inventory/hosts.ini playbooks/facts.yml
```

`--syntax-check` checks the playbook structure without running its tasks.
Facts are gathered at the start because the play has `gather_facts: true`.

### 2. Practice files and loops

```bash
ansible-playbook -i inventory/hosts.ini playbooks/directory.yml
ansible-playbook -i inventory/hosts.ini playbooks/loop.yml
```

Run either command twice. The first run creates the requested directory or
directories; the next run should report them as already correct.

### 3. Install and start Nginx

```bash
ansible-playbook --syntax-check -i inventory/hosts.ini playbooks/webserver.yml
ansible-playbook -i inventory/hosts.ini playbooks/webserver.yml --ask-become-pass
```

`--ask-become-pass` asks for the managed VM user's `sudo` password in the
terminal. It is not stored in the inventory. The `apt` task ensures Nginx is
installed; the `service` task ensures it is running and enabled at boot.

### 4. Render and serve the HTML page

```bash
ansible-playbook --syntax-check -i inventory/hosts.ini playbooks/site.yml
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --ask-become-pass
```

The template is rendered on the control node using the variables and facts,
then Ansible writes the result to `/var/www/html/index.html` on the VM. The
page is written to the Nginx document root. When the web role is applied, port
`80` proxies to Flask and port `8080` serves this static learning page.

The role-based web configuration proxies port `80` to the Flask application.
The static HTML learning page is served on port `8080`. To test the page:

```bash
WEB1_IP="REPLACE_WITH_web1_ADDRESS_FROM_inventory/hosts.ini"
curl --max-time 5 "http://${WEB1_IP}:8080/"
```

Use the local inventory's current address; do not copy private lab addresses
into this README.

### 5. Try an extra variable

This overrides the title for this run without editing the variable files:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml \
  --ask-become-pass \
  -e '{"site_title":"Temporary command-line title"}'
```

Run the playbook without `-e` afterward and the title returns to the value in
`host_vars/web1.yml`.

### 6. Practice a handler

This standalone practice playbook writes the Nginx configuration, checks it
with `nginx -t`, and reloads Nginx only when the template task changes the file.
The same handler behavior is now included in the `web` role.

```bash
ansible-playbook --syntax-check -i inventory/hosts.ini playbooks/nginx-handler.yml
ansible-playbook -i inventory/hosts.ini playbooks/nginx-handler.yml --ask-become-pass
```

On the first run, the template should change the configuration and notify the
handler. On an unchanged later run, the handler should not run. The proxy on
port `80` should continue to work as well.

### 7. Deploy using the reusable web role

Check and run the role-based playbook:

```bash
ansible-playbook --syntax-check playbooks/deploy-web-role.yml
ansible-playbook playbooks/deploy-web-role.yml --ask-become-pass
```

The role ensures Nginx, the page, and both server blocks are present. Validate
the application proxy and static page from the web host:

```bash
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1/ return_content=true'
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1/health return_content=true'
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1:8080/ return_content=true'
```

### 8. Deploy and validate all three tiers

Install the declared PostgreSQL collection if it is not already available:

```bash
ansible-galaxy collection install -r requirements.yml
```

Check and deploy the complete stack. Vault and become passwords are prompted
for securely by Ansible; do not put them in the command line or repository.

```bash
ansible-playbook --syntax-check --ask-vault-pass playbooks/deploy-three-tier.yml
ansible-playbook --ask-vault-pass --ask-become-pass playbooks/deploy-three-tier.yml
```

The plays run in database, application, then web order. After the first
successful deployment, a repeat run should report `changed=0` for all three
hosts.

Validate passwordless SSH and the end-to-end HTTP/database flow:

```bash
ansible all -m ansible.builtin.ping
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1/ return_content=true'
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1/health return_content=true'
ansible web -m ansible.builtin.uri -a 'url=http://127.0.0.1:8080/ return_content=true'
```

Expected results are `pong` from all hosts, `status: running` from the app
route, `database: connected` from `/health`, and the HTML page from port 8080.
The `/health` endpoint runs `SELECT 1`; it does not modify database data.

## How to read Ansible results

- `ok` means a task ran and the system was already in the desired state, or
  the task was informational.
- `changed` means Ansible made a change. A first installation or first
  template deployment should change something.
- `failed` means a task did not complete successfully.
- `unreachable` means Ansible could not connect to that host.
- `skipped` means a condition such as `when` was false.

A `changed` result from the ad hoc `ansible.builtin.command` task used to run
`cat` does not mean the file changed. Ansible cannot generally know whether an
arbitrary command changes the system, so command tasks report changed by
default. In a playbook, a known read-only command can use `changed_when: false`.

The Python interpreter discovery warning seen in this lab is informational:
Ansible found Python on the VM. It is not a task failure.

## Troubleshooting: APT says a release file is not valid yet

The web-role run initially failed while refreshing APT because the VM clock was
about 42 hours behind the WSL control-node clock. APT correctly refused
repository metadata dated in the VM's future. This was a clock-sync problem,
not an Ansible role or repository configuration problem.

The VM used Chrony, not `systemd-timesyncd`, so
`timedatectl timesync-status` reported that its required service was unavailable.
Chrony's `tracking` output initially showed `Leap status: Not synchronised`.
After requesting new samples with `chronyc burst 4/4`, Chrony selected a valid
source and reported `Leap status: Normal`. The large remaining offset was then
corrected with `chronyc makestep`, and `date -u` confirmed the VM and WSL clocks
matched. The role then completed successfully.

For diagnosis, compare the clocks and inspect Chrony:

```bash
date -u
ansible web -m ansible.builtin.command -a 'date -u'
ansible web -m ansible.builtin.shell -a 'chronyc tracking && chronyc sources -v'
```

Only after Chrony reports a valid synchronized source should an administrator
consider `chronyc makestep` for a large offset:

```bash
ansible web -b --ask-become-pass \
  -m ansible.builtin.command -a 'chronyc burst 4/4'
# Wait briefly and verify chronyc tracking reports Leap status: Normal.
ansible web -b --ask-become-pass \
  -m ansible.builtin.command -a 'chronyc makestep'
```

Do not disable APT's repository-date checks to work around an incorrect system
clock.

## Security and publishing

- Keep the working `inventory/hosts.ini` local. Before publishing, create it
  from `inventory/hosts.ini.example` and fill in your own host addresses,
  usernames, and private-key path locally.
- Keep the SSH private key and Vault password out of the repository. The
  database password is stored in the encrypted
  `inventory/group_vars/database/vault.yml` file and is protected with
  `no_log` and restrictive permissions when deployed to the app host.
- Use a strong Vault password and do not commit a Vault password file.
- Review the repository contents before pushing to GitHub. The README and
  example inventory must not contain real machine-specific values.

## Next learning modules

The three-tier deployment practices playbooks, roles, inventory, group and
host variables, templates, handlers, facts, ad hoc commands, and idempotency.
Continue the syllabus with deployment strategies (`serial`, `free`, and
parallel execution), YAML anchors, delegation and `run_once`, imports and
includes, loops and filters, custom Python modules, plugin development, and
Ansible Galaxy collections.
