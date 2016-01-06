Creating zone:
```Shell
root@solaris-live:/vpool# zonecfg -z zone1
Use 'create' to begin configuring a new zone.
zonecfg:zone1> create
create: Using system default template 'SYSdefault'
zonecfg:zone1> set zonepath=/prod/zone1
zonecfg:zone1> verify; commit; exit
root@solaris-live:/vpool#
```
The -z switch introduces the zone you want to add (or modify).

Checking zones on system:
```Shell
root@solaris-live:/vpool# zoneadm list
global
root@solaris-live:/vpool# zoneadm list -cv
  ID NAME             STATUS      PATH                         BRAND      IP    
   0 global           running     /                            solaris    shared
   - voice            installed   /rpool/voice                 solaris    excl  
   - zone1            configured  /prod/zone1                  solaris    excl 
```


show info about zone:
```Shell
root@solaris-live:# zonecfg -z zone1 info
zonename: zone1
zonepath: /prod/zone1
brand: solaris
autoboot: false
autoshutdown: shutdown
bootargs: 
file-mac-profile: 
pool: 
...

```

Now add memory to zone1:
```Shell
root@solaris-live:/vpool# zonecfg -z zone1
zonecfg:zone1> add capped-memory
zonecfg:zone1:capped-memory> set physical=1g
zonecfg:zone1:capped-memory> set swap=512m
zonecfg:zone1:capped-memory> end
zonecfg:zone1> verify; commit; exit
root@solaris-live:/vpool# zonecfg -z zone1 info capped-memory
capped-memory:
	physical: 1G
	[swap: 512M]
root@solaris-live:/vpool# 

```

```Shell
```

```Shell
```