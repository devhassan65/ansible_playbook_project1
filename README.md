# Ansible Multi-Server Package Management Automation

A beginner-friendly Ansible Configuration Management project demonstrating automated package updates across multiple Linux servers, including **Ubuntu and Amazon Linux**.

This project uses Ansible Inventory, Playbooks, and configuration files to automate routine Linux system maintenance from a centralized Ansible control node.

## Project Overview

Managing multiple Linux servers manually requires connecting to each server and executing package management commands individually.

Ansible simplifies this process by allowing administrators to automate server maintenance through YAML playbooks.

This project automates:

- Updating Ubuntu package repositories.
- Upgrading Ubuntu system packages.
- Updating Amazon Linux packages.
- Managing multiple remote servers through a single inventory.
- Executing configuration management tasks from one control node.

## Architecture

```mermaid id="v7n3pa"
flowchart TD
    A[Ansible Control Node] --> B[Ansible Configuration]
    B --> C[Ansible Inventory]
    C --> D[Ubuntu Servers]
    C --> E[Amazon Linux Servers]

    D --> F[Ubuntu Package Management]
    E --> G[Amazon Linux Package Management]

    F --> H[APT Update]
    H --> I[APT Distribution Upgrade]

    G --> J[YUM Package Update]

    I --> K[Updated Ubuntu Systems]
    J --> L[Updated Amazon Linux Systems]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Ansible | Configuration management |
| Ansible Playbooks | Automation tasks |
| Ansible Inventory | Managed server organization |
| Ansible Configuration | Project-specific settings |
| Ubuntu | Managed Linux operating system |
| Amazon Linux | Managed Linux operating system |
| APT | Ubuntu package management |
| YUM | Amazon Linux package management |
| SSH | Remote server connectivity |
| YAML | Ansible configuration language |

## Repository Structure

```text
ansible_playbook_project1/
│
├── inventory/
│   └── hosts
│
├── ansible.cfg
├── site.yml
└── README.md
```

## Key Features

### 1. Centralized Ansible Inventory

The project uses an inventory file to define managed Linux servers.

This allows Ansible to connect to multiple remote machines and execute automation tasks centrally.

### 2. Ubuntu Package Management

The playbook detects Ubuntu servers using Ansible facts.

It performs:

- Package repository cache updates.
- Distribution package upgrades using APT.

Example task:

```yaml
- name: Update Ubuntu servers
  apt:
    update_cache: yes
    upgrade: dist
  when: ansible_distribution == "Ubuntu"
```

### 3. Amazon Linux Package Management

For Amazon Linux servers, the playbook uses YUM.

It performs package updates using:

```yaml
- name: Update Amazon Linux servers
  yum:
    name: "*"
    state: latest
  when: ansible_distribution == "Amazon"
```

### 4. OS-Based Conditional Execution

Ansible gathers facts about managed servers before executing tasks.

The `when` condition ensures that Ubuntu-specific package management tasks execute only on Ubuntu, while Amazon Linux tasks execute only on Amazon Linux.

This makes one playbook capable of managing different Linux distributions.

### 5. Ansible Configuration

The `ansible.cfg` file defines:

- Default inventory location.
- SSH host key checking behavior.
- SSH private key path.
- Remote Python interpreter.
- Retry file behavior.

This allows Ansible to use project-specific configuration without repeatedly specifying all settings in commands.

## Prerequisites

Before running this project, prepare:

- Ansible control node.
- Ansible installed on the control node.
- Ubuntu managed server.
- Amazon Linux managed server.
- SSH connectivity to managed servers.
- SSH private key.
- Sudo privileges on managed servers.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/devhassan65/ansible_playbook_project1.git

cd ansible_playbook_project1
```

### 2. Install Ansible

On an Ubuntu control node:

```bash
sudo apt update

sudo apt install ansible -y
```

Verify installation:

```bash
ansible --version
```

### 3. Configure Inventory

Open the inventory file:

```bash
nano inventory/hosts
```

Add your managed servers:

```ini
[ubuntu_servers]
ubuntu-server ansible_host=UBUNTU_PRIVATE_IP ansible_user=ubuntu

[amazon_servers]
amazon-server ansible_host=AMAZON_PRIVATE_IP ansible_user=ec2-user
```

Replace the example IP addresses with your actual server private IPs.

### 4. Configure SSH Access

Ensure your Ansible control node can connect to both managed servers.

Test SSH connectivity:

```bash
ssh ubuntu@UBUNTU_PRIVATE_IP
```

For Amazon Linux:

```bash
ssh ec2-user@AMAZON_PRIVATE_IP
```

### 5. Verify Ansible Inventory

```bash
ansible-inventory --list
```

Check connectivity:

```bash
ansible all -m ping
```

### 6. Execute the Playbook

Run the main playbook:

```bash
ansible-playbook site.yml
```

Ansible will:

1. Connect to all configured inventory hosts.
2. Gather system information.
3. Identify the operating system.
4. Update Ubuntu packages using APT.
5. Update Amazon Linux packages using YUM.
6. Display the execution results.

## Verification

Check connectivity:

```bash
ansible all -m ping
```

Check Ubuntu package information:

```bash
ansible ubuntu_servers -m shell -a "apt list --upgradable"
```

Check Amazon Linux package information:

```bash
ansible amazon_servers -m shell -a "yum check-update"
```

Check playbook syntax:

```bash
ansible-playbook site.yml --syntax-check
```

Run in check mode:

```bash
ansible-playbook site.yml --check
```

Run with verbose output:

```bash
ansible-playbook site.yml -v
```

## Useful Ansible Commands

| Command | Purpose |
|---|---|
| `ansible --version` | Check Ansible version |
| `ansible-inventory --list` | Display inventory |
| `ansible all -m ping` | Test server connectivity |
| `ansible-playbook site.yml` | Execute playbook |
| `ansible-playbook site.yml --check` | Preview changes |
| `ansible-playbook site.yml --syntax-check` | Validate playbook syntax |

## Security Best Practices

- Use private IP addresses for internal server communication.
- Restrict SSH access through security groups.
- Never commit SSH private keys to GitHub.
- Use Ansible Vault for sensitive variables.
- Avoid disabling SSH host key checking in production.
- Use least-privilege access wherever possible.
- Review package updates before applying them to production servers.

## Learning Outcomes

Through this project, I practiced:

- Ansible Configuration Management.
- Creating and managing Ansible Playbooks.
- Configuring Ansible Inventory.
- Managing multiple Linux distributions.
- Using Ansible Facts and Conditional Execution.
- Automating APT package management.
- Automating YUM package management.
- Managing remote Linux servers through SSH.
- Centralized Linux system maintenance.



- GitHub: https://github.com/devhassan65
- LinkedIn: https://linkedin.com/in/hassan-zia-29b5b93b

