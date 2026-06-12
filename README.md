# LAMPStack-Repo

Ansible playbook to automate the installation and hardening of a **LAMP stack** (Linux, Apache, MySQL, PHP) on AWS EC2 instances running Ubuntu.

---

## Prerequisites

- An AWS account with permission to launch EC2 instances
- A local machine with Ansible installed (Linux/macOS or WSL on Windows)
- The AWS CLI configured (`aws configure`)

---

## Step 1 — Launch an EC2 Instance on AWS

1. Log in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Navigate to **EC2 → Launch Instance**
3. Configure the instance:
   - **Name:** `lamp-server`
   - **AMI:** Ubuntu Server 22.04 LTS (Free Tier eligible)
   - **Instance type:** `t2.micro` (Free Tier)
   - **Key pair:** Create a new key pair (e.g. `lamp-key`), download the `.pem` file
4. Under **Network settings**, create or select a Security Group with these inbound rules:

   | Type  | Port | Source    |
   |-------|------|-----------|
   | SSH   | 22   | My IP     |
   | HTTP  | 80   | 0.0.0.0/0 |
   | HTTPS | 443  | 0.0.0.0/0 |

5. Click **Launch Instance** and wait until the state shows **running**
6. Note the **Public IPv4 address** of your instance

---

## Step 2 — Install Ansible on Your Control Node

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

---

## Step 3 — Set Up SSH Access

Move your downloaded `.pem` key to a safe location and restrict its permissions:

```bash
mv ~/Downloads/lamp-key.pem ~/.ssh/lamp-key.pem
chmod 400 ~/.ssh/lamp-key.pem
```

Test SSH access to your EC2 instance:

```bash
ssh -i ~/.ssh/lamp-key.pem ubuntu@<YOUR_EC2_PUBLIC_IP>
```

---

## Step 4 — Clone This Repository

```bash
git clone https://github.com/emmaajebit/LAMPStack-Repo.git
cd LAMPStack-Repo
```

---

## Step 5 — Create Your Ansible Inventory

Create a file named `inventory.ini` in the project root:

```ini
[ec2]
<YOUR_EC2_PUBLIC_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/lamp-key.pem
```

---

## Step 6 — Set the Vault Password

Create a local `.vault_password` file (this is excluded from git via `.gitignore`):

```bash
echo "your-vault-password" > .vault_password
chmod 600 .vault_password
```

> Contact the repo owner for the vault password if you are a collaborator.

---

## Step 7 — Run the Playbook

```bash
ansible-playbook "# ansible playbook to install LAMP.yml" \
  --vault-password-file .vault_password \
  -i inventory.ini
```

---

## Step 8 — Verify the Installation

Open your browser and navigate to:

```
http://<YOUR_EC2_PUBLIC_IP>
```

You should see the **Apache2 Ubuntu Default Page**.

To verify PHP is working, create a test file on the server:

```bash
ssh -i ~/.ssh/lamp-key.pem ubuntu@<YOUR_EC2_PUBLIC_IP> \
  "echo '<?php phpinfo(); ?>' | sudo tee /var/www/html/info.php"
```

Then visit `http://<YOUR_EC2_PUBLIC_IP>/info.php` in your browser.

---

## Project Structure

```
.
├── # ansible playbook to install LAMP.yml   # Main playbook
├── group_vars/
│   └── ec2/
│       └── vault.yml                        # AES256-encrypted MySQL password
├── inventory.ini                            # Your EC2 host (not committed)
└── .vault_password                          # Vault decryption key (not committed)
```

---

## Security Notes

- `.vault_password` and `inventory.ini` are excluded from version control via `.gitignore`
- MySQL root password is stored encrypted in `group_vars/ec2/vault.yml` (AES256)
- To re-key the vault: `ansible-vault rekey group_vars/ec2/vault.yml`
- Delete `/var/www/html/info.php` from the server after testing — it exposes PHP configuration

---

## Author

Emmanuel Ajebit
