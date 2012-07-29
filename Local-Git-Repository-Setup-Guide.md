```bash
## Setup Git User Account
adduser -s $(which git-shell) git
usermod -a -G www-data git
usermod -a -G developers git
mkdir -p /home/git/.ssh
touch /home/git/.ssh/authorized_keys
chmod 600 /home/git/.ssh/authorized_keys
chmod 700 /home/git/.ssh
chown -R git:git /home/git/.ssh
```

```bash
echo "AllowUsers git" | tee -a /etc/ssh/sshd_config
```