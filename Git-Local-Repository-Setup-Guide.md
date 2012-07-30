The goal of this guide is to show you how to setup a local [git](http://git-scm.com/) repository with a web interface on your local machine. The process involved creating a shared git user account to access the repository. The account is shared in the sense that all repository users will use it to push/pull from the server, but git is setup to give each user credit for their work.

1. First, we create the git user and set the account up for SSH Public Key Authentication and no terminal login
```bash
#Setup Git User Account
sudo adduser --shell $(which git-shell) --gecos 'git version control' --disabled-password git

#Add git user to the appropriate groups
sudo usermod -a -G www-data git
sudo usermod -a -G developers git

#Setup authorized_keys file for access
sudo mkdir -p /home/git/.ssh
sudo touch /home/git/.ssh/authorized_keys
sudo chmod 600 /home/git/.ssh/authorized_keys
sudo chmod 700 /home/git/.ssh
sudo chown -R git:git /home/git/.ssh
```
1. Allow the `git` user to access the system via SSH
```bash
echo "AllowUsers git" | sudo tee -a /etc/ssh/sshd_config

#Restart SSH server for configuration to take affect
sudo service ssh restart
```