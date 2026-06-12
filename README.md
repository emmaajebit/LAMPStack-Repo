# LAMPStack-Repo

Ansible playbook to automate the installation and hardening of a **LAMP stack** (Linux, Apache, MySQL, PHP) on AWS EC2 instances.

## What It Does

- Installs and enables **Apache 2** with `mod_rewrite`
- Installs and enables **MySQL Server** with security hardening (root password, removes anonymous users and test DB)
- Installs **PHP** and common modules (`php-mysql`, `php-cli`, `php-cgi`, `php-gd`, `libapache2-mod-php`)
- Uses **Ansible Vault** (AES256) to protect the MySQL root password
- Idempotent — safe to run multiple times

## Prerequisites

- Ansible installed on your control node
- AWS EC2 instances running Ubuntu/Debian
- Target hosts defined under the `ec2` group in your inventory

## Project Structure

```
.
├── # ansible playbook to install LAMP.yml   # Main playbook
├── group_vars/
│   └── ec2/
│       └── vault.yml                        # AES256-encrypted MySQL password
└── .vault_password                          # Vault decryption key (local only, not committed)
```

## Usage

```bash
# Run the playbook
ansible-playbook "# ansible playbook to install LAMP.yml" \
  --vault-password-file .vault_password \
  -i inventory.ini
```

## Security Notes

- `.vault_password` is excluded from version control via `.gitignore` — never commit it
- MySQL root password is stored encrypted in `group_vars/ec2/vault.yml`
- To re-key the vault: `ansible-vault rekey group_vars/ec2/vault.yml`

## Author

Emmanuel Ajebit
