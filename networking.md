Physical layer
machine is somehow connected to a network - The physical link is defined generally by a network interface controller (NIC)
that attaches to your medium of choice. For cabled access, the common choice is
Ethernet.

The MAC(Media
Access Control (MAC) address) is a value that comes from your NIC hardware, not the operating
system
```Shell
root@solaris-live:~# dladm show-phys
LINK              MEDIA                STATE      SPEED  DUPLEX    DEVICE
net0              Ethernet             up         1000   full      e1000g0
root@solaris-live:~# dladm show-phys -m    //show MAC address
LINK                SLOT     ADDRESS            INUSE CLIENT
net0                primary  0:c:29:f6:43:af    yes   net0

```


```Shell
```


```Shell
```


```Shell
```

```Shell
```