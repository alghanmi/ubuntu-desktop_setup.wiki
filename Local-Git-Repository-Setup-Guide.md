```bash
## Setup Git User Account
sudo adduser --shell $(which git-shell) --gecos 'git version control' --disabled-password git
sudo usermod -a -G www-data git
sudo usermod -a -G developers git
sudo mkdir -p /home/git/.ssh
sudo touch /home/git/.ssh/authorized_keys
sudo chmod 600 /home/git/.ssh/authorized_keys
sudo chmod 700 /home/git/.ssh
sudo chown -R git:git /home/git/.ssh
```

```bash
echo "AllowUsers git" | sudo tee -a /etc/ssh/sshd_config
```