# Ansible Playbooks: Install Docker and Add SSH Keys

Small **Ansible playbooks** for server setup on Ubuntu and EC2:

| File | What it does |
|---|---|
| `install-docker` | Installs Docker (apt dependencies, Docker GPG key and repository) on the `webservers` group |
| `add-key.yaml` | Adds an SSH public key to `authorized_keys` on the `hosts_to_add_key` group |
| `host` | Example inventory (`ec2_source`, `ec2_dest`) |

**Keywords:** ansible, ansible playbook, install docker, ubuntu, ssh key, configuration management

## Adding SSH Key

To add the SSH key, make sure you have the same PEM key on the target servers.

Run Command example:

```bash
ansible-playbook -i hosts install_docker.yaml
ansible-playbook add-key.yml -i hosts --key-file /home/ubuntu/ansible/key.pem

---

> **Note:** This repository was migrated from an older GitHub account. Review credentials, secrets, variables, CI/CD settings, hardcoded paths and endpoints before using it.
