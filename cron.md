```SHELL
export EDITOR=vi  //for any problem with opening windows

crontab -e     //edit crontab of user currently performing this command
crontab -e [username]
```


verify crontab changes
```SHELL
# crontab -l [username]
```

crontab files location
```SHELL
ls -l /var/spool/cron/crontabs
```