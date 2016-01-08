### Physical layer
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

root@solaris-live:~# arp -a   
Net to Media Table: IPv4
Device   IP Address               Mask      Flags      Phys Addr
------ -------------------- --------------- -------- ---------------
net0   192.168.0.100        255.255.255.255 SPLA     00:0c:29:f6:43:af
net0   10.0.0.42            255.255.255.255 SPLA     00:0c:29:f6:43:af
net0   Comtrend             255.255.255.255          38:72:c0:4c:7c:3f


```

### Data-Link Layer
data link layer is responsible for communications
between systems on the same local network
the data link layer provides the means to implement the ARP cache
The data link layer is also known as Layer 2, and it is where many network
devices, such as hubs and simple switches, support connecting machines into local
area networks (LANs).

```Shell
root@solaris-live:~# dladm show-link
LINK                CLASS     MTU    STATE    OVER
net0                phys      1500   up       --

```


```Shell
```


```Shell
```

```Shell
```