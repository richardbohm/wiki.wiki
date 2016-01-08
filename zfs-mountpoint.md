presuming I have created pool vpool and i wanted to create new filesystem under /prod

```sh
# zfs create vpool/prod
# zfs set mountpoint=/prod vpool/prod
```

Show all mounted filesystems:
```sh
# zfs mount | grep vpool
vpool                           /vpool
vpool/prod                      /prod
root@solaris-live:/vpool# 

```


Unmounting - using /test or vpool/test - both works
```sh
root@solaris-live:/vpool# zfs mount | grep vpool
vpool                           /vpool
vpool/prod                      /prod
vpool/prod2                     /test
root@solaris-live:/vpool# zfs unmount /test
root@solaris-live:/vpool# zfs mount | grep vpool
vpool                           /vpool
vpool/prod                      /prod
root@solaris-live:/vpool# 

```

Destroy zfs
```sh
# zfs destroy vpool/test
```