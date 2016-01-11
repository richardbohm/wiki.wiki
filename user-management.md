Creating user:
```Shell
useradd john  //user john is created
```

Look on default settings
```Shell
#useardd -D
GROUP=100
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
CREATE_MAIL_SPOOL=yes
```

create with another home directory
```Shell
#useradd -d /var/home/john john
```

Change anything via usermod
```Shell
usermod -d /var/home/johny john    //change home directory for user john
```

Add user to any group  //-G groups   -a append(do not lose previous groups)
```Shell
# usermod -a -G <groupname> username
```

Set passowrd
```Shell
passwd john
```

set password not via interactive prompt
```Shell
# echo hello | passwd --stdin john    //set password: hello to user account: john
```

```Shell
```