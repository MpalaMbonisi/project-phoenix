# Project Phoenix

Learning Ansible by building a highly available web stack from scratch, entirely as code.

This repo is my hands-on work through an Ansible course. The scenario: I'm the only DevOps engineer at a startup, starting from empty servers. Step by step, I build a load-balanced web infrastructure with an application tier and a database, all managed with Ansible.

## Goals

- Learn Ansible properly: inventory, ad-hoc commands, playbooks, variables, templates, roles, Vault, rolling deployments, linting and debugging.
- Practice real-world habits: idempotency, no secrets in git, no manual changes on servers, small commits per task.

## Target architecture

```
                 Control node (Fedora)
                 ansible.cfg + inventory
                         |
                        SSH
        +----------------+-----------------+
        |                |                 |
   [balancers]      [appservers]       [dbservers]
     vm-lb          vm-app, vm-app-02    vm-db
     Nginx          Nginx app page,      PostgreSQL
                    app users,
                    config files
        \________________|_________________/
                    [production]
```

The app tier runs on two servers, which allows rolling updates with drain, smoke test and rollback.

## Lab environment

| Item | Value |
|---|---|
| Control node | Fedora Linux |
| Hypervisor | KVM/QEMU via libvirt and virt-manager |
| Managed nodes | Ubuntu Server 24.04 LTS VMs, created from the Ubuntu cloud image with cloud-init |
| Network | libvirt `default` NAT network (192.168.122.0/24), static IPs |
| Ansible | Installed with `pipx` |
| Tooling | `ansible-lint`|

| VM | Role | IP |
|---|---|---|
| vm-lb | Load balancer | 192.168.122.11 |
| vm-app | Application server | 192.168.122.12 |
| vm-app-02 | Application server | 192.168.122.14 |
| vm-db | Database | 192.168.122.13 |

The VM build scripts are kept outside this repo.

## Coursework

- Lab setup (VMs, networking, Ansible installed, clean snapshots)
- Task 1: Infrastructure foundation (SSH, `ansible.cfg`, inventory)
- Task 2: Ad-hoc commands (users, keys, permissions, cleanup)
- Task 3: First playbook (Nginx and PostgreSQL)
- Task 4: Variables, loops, facts and magic variables
- Task 5: Jinja2 templates and dynamic load balancer config
- Task 6: Roles and Ansible Galaxy
- Task 7: Ansible Vault and performance tuning
- Task 8: Rolling deployments with rescue and rollback
- Task 9: Linting, check mode and debugging

## Conventions
- No plain-text secrets in git. Secrets are encrypted with Ansible Vault.
- One commit per milestone, with a tag per finished task (`task-1`, `task-2`, ...).