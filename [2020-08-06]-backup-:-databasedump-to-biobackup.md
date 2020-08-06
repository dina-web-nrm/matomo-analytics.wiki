# pre-requirements

## machines
host-machine : nrmbirdringing
target:biobackup

## ssh-setup
file: /home/ingierli/.ssh/config <p>

```
Host biobackup
	Hostname <ip>
	User <user>
	IdentityFile ~/.ssh/biobackup_rsa
```

# script
/home/ingierli/repo/test-matomo/bin/backup-to-isit.sh

# crontab 
for user <user> <p>

```
15 10 * * * cd /home/<user>/repo/test-matomo/bin && ./backup-to-isit.sh
15 13 * * * cd /home/ingierli/repo/test-matomo/bin && ./cleanup-local-30days.sh
```

