Listing all snapshots:
```Shell
root@solaris-live:~# zfs list -t snap
NAME                                              USED  AVAIL  REFER  MOUNTPOINT
rpool/ROOT/solaris@install                        112M      -  3.96G  -
rpool/ROOT/solaris/var@install                   7.18M      -   389M  -
rpool/voice/rpool/ROOT/solaris@install           1.25M      -   635M  -
rpool/voice/rpool/ROOT/solaris/var@install       1.26M      -  43.7M  -
vpool/prod/zone1/rpool/ROOT/solaris@install       492K      -   635M  -
vpool/prod/zone1/rpool/ROOT/solaris/var@install   987K      -  48.5M  -

```

creating snapshot (first creating filesystem, then snapshot)
```Shell
root@solaris-live:~# zfs create vpool/test
root@solaris-live:~# zfs set mountpoint=/test vpool/test
root@solaris-live:/test# zfs snapshot vpool/test@5pm
root@solaris-live:/test# zfs list -t snap vpool/test@5pm
NAME            USED  AVAIL  REFER  MOUNTPOINT
vpool/test@5pm     0      -  32.5K  -

```

creating clone to some location under same pool
```Shell
root@solaris-live:/test# zfs clone vpool/test@5pm vpool/clonehere2
root@solaris-live:/vpool/clonehere2# ls
file1  file2  file3

```

Destroying clonehere2 
```Shell
zfs destroy vpool/clonehere2
```