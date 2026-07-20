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

✔ Learned Ansible Galaxy

✔ Understood Production Folder Structure

✔ Prepared Interview Notes
