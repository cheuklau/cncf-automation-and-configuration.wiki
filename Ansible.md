## Introduction

- No custom agents or additional open ports
- Leverages existing SSH daemon
- Manage new remote machines instantly
- Usable as non-root

## Installation

### Basics

- [Source](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
- Install on a single host (control node)
- From control node, Ansible can manage a fleet of machines remotely via SSH
- Simple CLI with no databases or daemons required
- Control node needs to be UNIX-based with Python 3.9+
- Managed nodes requires Python 2.7 or 3.5-3.11 to run Ansible library code
- Managed node also needs a user account that can SSH to control node

### Selecting an Ansible package and version 

- `ansible-core` is the minimalist runtime package
- `ansible` contains community-curated [Ansible Collections](https://docs.ansible.com/ansible/latest/collections_guide/index.html#collections) which may include playbooks, roles, modules and plugins to achieve a particular goal

### Installing and upgrading Ansible

- Locate Python interpreter path
- Ensure `pip` is available
- To install: `python3 -m pip install --user ansible`
- To upgrade: `python3 -m pip install --upgrade --user ansible`

## Usage

### Building Ansible Inventories

- Inventory is a list of managed nodes or hosts that Ansible deploys and configures
- Define groups to run automation tasks on multiple nodes at the same time
- Use patterns to select the hosts or groups Ansible should run against
- Define in `/etc/ansible/hosts`
- Define in INI or YAML format e.g., in YAML:
```
all:
  hosts:
    mail.example.com:
  children:
    webservers:
      hosts:
        foo.example.com:
        bar.example.com:
    dbservers:
      hosts:
        one.example.com:
        two.example.com:
        three.example.com:
```
- Two default groups `all` and `ungrouped`
  * `all` contains every host
  * `ungrouped` contains all hosts that don't have another group besides `all`
- Hosts can belong to more than one group
  * Create groups that track:
    1. What i.e., an app, stack or microservice
    2. Where i.e., datacenter or region
    3. When i.e., development stage to avoid testing on prod

### Ansible CLI

- Can use to run ad hoc commands for tasks that are rarely repeated e.g., power off all machines for vacation
```
$ ansible [pattern] -m [module] -a "[module options]"
```
- Example: reboot all servers in the `atlanta` group 10 at a time:
```
$ ansible atlanta -a "/sbin/reboot" -f 10
```

### Ansible Playbooks

- Playbooks offer a repeatable, reusable configuration management and multi-machine deployment system
- If you need to execute a task with Ansible more than once, write a playbook and put it under source control
- [Example playbooks](https://github.com/ansible/ansible-examples)
- To run a playbook: `ansible-playbook playbook.yml`
- To lint a playbook: `ansible-lint playbook.yml`

### Ansible Vault

- Encrypts variables and files to protect passwords and keys rather than leaving them as plaintext in playbooks or roles
- Need one or more passwords to encrypt and decrypt content
- Use passwords with `ansible-vault` CLI tool to create and view encrypted variables, create encrypted files, re-key or de-key files
- Place encrypted content under source control
- Use `ansible.cfg` to specify location of password file or always prompt for the password
- Can also store Vault passwords in a third-party tool e.g., AWS secret manager and use a script to access them

### Ansible Modules and Plugins

- Ansible modules are units of code to control system resources or execute system commands
- Ansible provides a module library that can execute directly on remote hosts or through playbooks
- Plugins are pieces of code that extend core Ansible functionality