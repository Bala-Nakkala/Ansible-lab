# Ansible Learning Lab 🚀

This repository contains my hands-on Ansible practice, including inventory management, ad-hoc commands, playbooks, roles, Ansible Galaxy, and interview notes.

---

# Lab Environment

## Infrastructure

* **1 Control Node (Master)**

  * Ubuntu
  * Ansible Installed

* **2 Managed Nodes**

  * Ubuntu
  * SSH Enabled

Architecture:

```text
               Control Node
          (Ansible Installed)
                  |
        ---------------------
        |                   |
     Managed-1          Managed-2
```

---

# Step 1 - Install Ansible

```bash
sudo apt update
sudo apt install ansible -y
```

Verify:

```bash
ansible --version
```

---

# Step 2 - Generate SSH Key

On Control Node

```bash
ssh-keygen
```

This generates

```
~/.ssh/id_rsa
~/.ssh/id_rsa.pub
```

* id_rsa → Private Key
* id_rsa.pub → Public Key

---

# Step 3 - Copy Public Key to Managed Nodes

```bash
ssh-copy-id ubuntu@<Private-IP>
```

or manually copy

```
id_rsa.pub
```

into

```
~/.ssh/authorized_keys
```

on each managed node.

---

# Step 4 - Test SSH

```bash
ssh ubuntu@172.xx.xx.xx
```

If login works without password,

Ansible can communicate with the managed node.

---

# Project Structure

```text
Ansible-lab/
│
├── ansible.cfg
├── inventory/
│     └── hosts
│
├── playbooks/
│     ├── first-playbook.yml
│     ├── install-nginx.yml
│     ├── install-package.yml
│     ├── webservers.yaml
│
├── roles/
│     ├── common/
│     ├── git/
│     ├── docker/
│     └── nginx/
│
└── templates/
```

---

# ansible.cfg

```ini
[defaults]
inventory = inventory/hosts
host_key_checking = False
roles_path = roles
```

Purpose

* Default Inventory
* Disable Host Key Checking
* Tell Ansible where Roles exist

---

# Inventory

Example

```ini
[web]
web01 ansible_host=172.31.27.226
web02 ansible_host=172.31.18.100

[web:vars]
ansible_user=ubuntu
```

---

# Test Inventory

```bash
ansible all -m ping
```

Output

```text
web01 | SUCCESS
web02 | SUCCESS
```

---

# Frequently Used Ad-hoc Commands

## Ping

```bash
ansible all -m ping
```

---

## Hostname

```bash
ansible all -m command -a "hostname"
```

---

## Execute Shell

```bash
ansible all -m shell -a "hostname > /tmp/host.txt"
```

---

## Copy File

```bash
ansible all -m copy -a "src=test.txt dest=/tmp/test.txt"
```

---

## Create Directory

```bash
ansible all -b -m file -a "path=/opt/demo state=directory"
```

---

## Delete Directory

```bash
ansible all -b -m file -a "path=/opt/demo state=absent"
```

---

## Install Package

```bash
ansible all -b -m apt -a "name=nginx state=present"
```

---

## Start Service

```bash
ansible all -b -m service -a "name=nginx state=started"
```

---

# What are Modules?

Modules are reusable units of work executed by Ansible.

Examples

* ping
* command
* shell
* apt
* service
* copy
* file
* template
* user
* cron

Example

```bash
ansible all -m ping
```

Here

```
ping
```

is the module.

---

# Playbook

A Playbook is a YAML file that automates multiple tasks.

Example

```yaml
---
- name: Install Nginx
  hosts: web
  become: yes

  tasks:

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
```

Run

```bash
ansible-playbook playbooks/install-nginx.yml
```

---

# Variables

Example

```yaml
vars:
  package: nginx
  service: nginx
```

Usage

```yaml
apt:
  name: "{{ package }}"
```

Benefits

* Reusable
* Easy maintenance
* No duplicate code

---

# Roles

Roles organize Ansible code into reusable components.

Example

```text
roles/

git/
docker/
nginx/
common/
```

Each Role contains

```
tasks/
handlers/
files/
templates/
defaults/
vars/
meta/
```

---

# Role Example

Playbook

```yaml
roles:
  - common
  - git
  - docker
  - nginx
```

Execution

```
common

↓

git

↓

docker

↓

nginx
```

---

# Difference Between Playbook and Role

## Playbook

* Decides target servers
* Calls one or more roles
* Controls execution order

Example

```yaml
hosts: web

roles:
  - git
  - docker
```

---

## Role

Contains actual implementation

Examples

* Install Git
* Install Docker
* Configure Nginx
* Create Users

---

# Ansible Galaxy

Ansible Galaxy is the official repository for reusable Ansible Roles and Collections.

Create Role

```bash
ansible-galaxy init roles/git
```

Install Community Role

```bash
ansible-galaxy role install geerlingguy.mysql
```

Use

```yaml
roles:
  - geerlingguy.mysql
```

---

# Inventory Groups

Example

```ini
[web]
12 Servers

[app]
10 Servers

[k8s_workers]
123 Servers
```

Playbook

```yaml
hosts: web

roles:
  - nginx
```

Only

```
web
```

servers receive nginx.

---

# Install Git on Every Server

```yaml
hosts: all

roles:
  - git
```

---

# Real Production Structure

```text
Inventory

Web Servers
App Servers
Database Servers
Kubernetes Workers
Monitoring Servers

↓

Playbooks

↓

Roles

↓

Tasks

↓

Modules
```

---

# Important Interview Questions

### What is Inventory?

Inventory is a file that contains managed nodes grouped by purpose.

---

### What is a Module?

A module is a reusable unit of work executed by Ansible.

---

### Difference between command and shell?

**command**

* No shell
* No redirection (`>`, `|`, `&&`)

**shell**

* Uses shell
* Supports redirection, pipes and shell operators

---

### What is a Playbook?

A Playbook is a YAML file used to automate multiple tasks.

---

### What is a Role?

A Role organizes tasks, handlers, variables, templates and files into a reusable component.

---

### Difference Between Playbook and Role

Playbook

* Controls execution
* Selects hosts
* Calls roles

Role

* Performs implementation
* Reusable
* Modular

---

### What is Ansible Galaxy?

Ansible Galaxy is the official repository where community members publish reusable Ansible Roles and Collections.

---

# Commands to Remember

```bash
ansible --version

ansible all -m ping

ansible all -m command -a "hostname"

ansible all -m shell -a "hostname"

ansible all -b -m apt -a "name=nginx state=present"

ansible all -b -m service -a "name=nginx state=started"

ansible-playbook playbooks/install-nginx.yml

ansible-galaxy init roles/nginx

ansible-galaxy role install geerlingguy.mysql
```

---

# Learning Outcome

✔ Installed Ansible

✔ Configured SSH Authentication

✔ Created Inventory

✔ Used Ad-hoc Commands

✔ Learned Important Modules

✔ Wrote Playbooks

✔ Used Variables

✔ Created Reusable Roles

✔ Used Multiple Roles in One Playbook

##########################################################################################

# Ansible Advanced Topics (Interview Notes)

This document contains important Ansible concepts frequently used in production environments and interviews.

---

# 1. Handlers

## Purpose

Handlers execute only when another task reports a change.

They are mainly used for restarting services after configuration changes.

## Example

```yaml
- name: Copy nginx configuration
  copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf
  notify: Restart Nginx

handlers:

- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

## Production Use

* Restart Nginx only when configuration changes.
* Restart Apache after SSL certificate update.
* Restart Docker after daemon.json changes.

---

# 2. Templates (Jinja2)

## Purpose

Templates generate configuration files dynamically using variables.

Extension

```text
.j2
```

Example Template

```text
server_name {{ hostname }};
```

Playbook

```yaml
- name: Deploy nginx configuration
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
```

Output

```text
server_name web01;
```

## Production Use

* nginx.conf
* Apache Virtual Hosts
* Prometheus Configuration
* Application Configuration
* HAProxy Configuration

---

# 3. Loops

## Purpose

Repeat the same task multiple times.

Example

```yaml
- name: Install packages
  apt:
    name: "{{ item }}"
    state: present

  loop:
    - git
    - curl
    - wget
    - vim
```

Instead of writing four different tasks, one task installs all packages.

## Production Use

* Install Packages
* Create Users
* Copy Files
* Create Directories

---

# 4. Conditionals (when)

## Purpose

Execute tasks only when a condition is true.

Example

```yaml
- name: Install Docker
  apt:
    name: docker.io
    state: present

  when:
    ansible_os_family == "Debian"
```

Another Example

```yaml
when:
  ansible_distribution == "Ubuntu"
```

## Production Use

* Ubuntu → apt
* RHEL → yum
* Skip unnecessary tasks
* OS-specific configuration

---

# 5. Tags

## Purpose

Run only selected tasks.

Example

```yaml
- name: Install Docker
  apt:
    name: docker.io
    state: present
  tags:
    - docker

- name: Install Git
  apt:
    name: git
    state: present
  tags:
    - git
```

Run only Docker

```bash
ansible-playbook site.yml --tags docker
```

Run only Git

```bash
ansible-playbook site.yml --tags git
```

## Production Use

* Install only Docker
* Restart only Nginx
* Run database tasks only
* Execute partial deployments

---

# 6. Variables

## Purpose

Avoid hardcoding values.

Example

```yaml
vars:
  package: nginx
```

Usage

```yaml
apt:
  name: "{{ package }}"
```

Benefits

* Reusable
* Easy Maintenance
* No Duplicate Code

---

# 7. Roles

## Purpose

Organize Ansible code into reusable components.

Example

```text
roles/

git/
docker/
nginx/
common/
```

Each Role contains

```text
tasks/
handlers/
templates/
files/
vars/
defaults/
meta/
```

Playbook

```yaml
roles:
  - common
  - git
  - docker
  - nginx
```

---

# 8. Ansible Galaxy

## Purpose

Official repository for reusable Roles and Collections.

Create New Role

```bash
ansible-galaxy init roles/docker
```

Install Community Role

```bash
ansible-galaxy role install geerlingguy.mysql
```

Use

```yaml
roles:
  - geerlingguy.mysql
```

---

# Production Flow

```text
Inventory
      │
      ▼
Playbook
      │
      ▼
Roles
      │
      ▼
Tasks
      │
 ┌────┼───────────────┐
 │    │       │       │
 ▼    ▼       ▼       ▼
Vars Loops  When  Templates
                    │
                    ▼
                 Notify
                    │
                    ▼
                 Handler
```

---

# Interview Questions

## What is a Handler?

A Handler is a special task that runs only when notified by another task after a change.

---

## What is a Template?

A Template is a Jinja2 file used to generate dynamic configuration files using variables.

---

## What is a Loop?

A Loop executes the same task multiple times with different values.

---

## What is "when"?

The "when" statement is used to execute tasks conditionally.

---

## What are Tags?

Tags allow execution of only selected tasks or roles from a playbook.

---

# Interview Summary

| Topic        | Purpose                         | Production Use         |
| ------------ | ------------------------------- | ---------------------- |
| Handlers     | Restart only when changes occur | Service restart        |
| Templates    | Dynamic configuration files     | nginx.conf, Prometheus |
| Loops        | Repeat tasks                    | Packages, Users        |
| Conditionals | Run tasks selectively           | OS-specific tasks      |
| Tags         | Execute selected tasks          | Partial deployments    |
| Variables    | Avoid hardcoding                | Reusable code          |
| Roles        | Modular automation              | Large projects         |
| Galaxy       | Community roles                 | Reusable automation    |

---

# Final Learning Path

✅ Inventory

✅ SSH Authentication

✅ Modules

✅ Ad-hoc Commands

✅ Playbooks

✅ Variables

✅ Roles

✅ Ansible Galaxy

✅ Handlers

✅ Templates

✅ Loops

✅ Conditionals

✅ Tags

These topics cover the majority of Ansible concepts used in daily DevOps work and are commonly discussed in DevOps interviews.


✔ Learned Ansible Galaxy

✔ Understood Production Folder Structure

✔ Prepared Interview Notes
