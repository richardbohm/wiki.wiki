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



```Shell
```


