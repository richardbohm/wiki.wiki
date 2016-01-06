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

Installing configured zone:
```Shell
root@solaris-live:~# zoneadm -z zone1 install
The following ZFS file system(s) have been created:
    vpool/prod/zone1
Progress being logged to /var/log/zones/zoneadm.20160106T155628Z.zone1.install
       Image: Preparing at /prod/zone1/root.

 Install Log: /system/volatile/install.5676/install_log
 AI Manifest: /tmp/manifest.xml.Swaael
  SC Profile: /usr/share/auto_install/sc_profiles/enable_sci.xml
    Zonename: zone1
Installation: Starting ...

        Creating IPS image
Startup linked: 1/1 done
        Installing packages from:
            solaris
                origin:  http://pkg.oracle.com/solaris/release/
DOWNLOAD                                PKGS         FILES    XFER (MB)   SPEED
Completed                            282/282   53274/53274  351.9/351.9  1.7M/s

PHASE                                          ITEMS
Installing new actions                   71043/71043
Updating package state database                 Done 
Updating package cache                           0/0 
Updating image state                            Done 
Creating fast lookup database                   Done 
Updating package cache                           1/1 
Installation: Succeeded

        Note: Man pages can be obtained by installing pkg:/system/manual

 done.

        Done: Installation completed in 459.171 seconds.


  Next Steps: Boot the zone, then log into the zone console (zlogin -C)

              to complete the configuration process.

Log saved in non-global zone as /prod/zone1/root/var/log/zones/zoneadm.20160106T155628Z.zone1.install
root@solaris-live:~# 

```

Zone is installed, now it is needed to be booted
```Shell
root@solaris-live:~# zoneadm list -cv
  ID NAME             STATUS      PATH                         BRAND      IP    
   0 global           running     /                            solaris    shared
   - voice            installed   /rpool/voice                 solaris    excl  
   - zone1            installed   /prod/zone1                  solaris    excl  
root@solaris-live:~# zoneadm -z zone1 boot
root@solaris-live:~# zoneadm list -cv
  ID NAME             STATUS      PATH                         BRAND      IP    
   0 global           running     /                            solaris    shared
   1 zone1            running     /prod/zone1                  solaris    excl  
   - voice            installed   /rpool/voice                 solaris    excl  
root@solaris-live:~# 

```

Now we can access the zone: (for the first time we configure users, network etc. - same as during solaris installation)
```Shell
sudo zlogin -C zone1
```
exitting zone
```Shell
oracle@zone1:~$ hostname
zone1
oracle@zone1:~$ exit
logout

zone1 console login: ~.
[Connection to zone 'zone1' console closed]
root@solaris-live:~# hostname
solaris-live
root@solaris-live:~# 

```

Uninstalling and deleting zone oca17:
```Shell
$ sudo zoneadm -z oca17 uninstall
Are you sure you want to uninstall zone oca17 (y/[n])? Y
Progress being logged to /var/log/zones/zoneadm.20130129T085457Z.oca17.uninstall
$ sudo zonecfg -z oca17 delete
Are you sure you want to delete zone oca17 (y/[n])? Y
Found user in files repository.
$ zoneadm list -cv
ID NAME STATUS PATH BRAND IP
0 global running / solaris shared
```


```Shell
```