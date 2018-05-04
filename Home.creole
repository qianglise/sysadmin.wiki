Welcome to the sysadmin wiki!

On CentOS 7, users who belong to the "wheel" group are allowed to use the sudo command.
disallow remote SSH access to the root account.
in /etc/ssh/sshd_config
PermitRootLogin no
systemctl reload sshd

disable your ability to log in through SSH using account passwords:
/etc/ssh/sshd_config
PasswordAuthentication no