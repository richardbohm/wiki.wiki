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
Maximum Transmission
Unit (MTU) or frame size


### Internet Protocol Layer
To connect machines on different
networks, you need the Internet Protocol layer, also known as Layer 3. The IP
layer defines address schemes that allow each host to identify itself, the network it
is connected to, and a mask value that divides a given IP address into its host and
station elements.

Using
the ipadm utility, you can observe both the data links available to the IP layer and
the addresses assigned to them
```Shell
root@solaris-live:~# ipadm show-if
IFNAME     CLASS    STATE    ACTIVE OVER
lo0        loopback ok       yes    --
net0       ip       ok       yes    --

root@solaris-live:~# ipadm show-addr
ADDROBJ           TYPE     STATE        ADDR
lo0/v4            static   ok           127.0.0.1/8
net0/v4           dhcp     ok           10.0.0.42/24
net0/v4static     static   ok           192.168.0.100/24
lo0/v6            static   ok           ::1/128
net0/v6           addrconf ok           fe80::20c:29ff:fef6:43af/10
net0/v6           addrconf ok           2a00:1028:96c9:412e:20c:29ff:fef6:43af/64

```


### Working with Data Links
|dladm Object Name | Type | Description |
| ------------- |:-------------:| -----:|
| aggr | Link aggregation | Combines multiple links into one virtual link |
| bridge | Virtual bridge | Connects two networks into a virtual single medium |
| etherstub | Virtual switch | Connects two or more data links |
| iptun | IP tunnel | Connects two disjointed IP networks |
| part | Infiniband partition link | Subdivides an Infiniband physical link |
| secobj | Security object | Stores passkeys used for Wi-Fi |
| vlan | Virtual LAN | Divides a network into virtual domains |
| vnic | Virtual NIC | Creates a logical network stack |
| wifi | Wireless access | Accesses wireless media |

show all properties data-link
```Shell
root@solaris-live:~# dladm show-linkprop net0
LINK     PROPERTY        PERM VALUE        EFFECTIVE    DEFAULT   POSSIBLE
net0     speed           r-   1000         1000         1000      -- 
net0     autopush        rw   --           --           --        -- 
net0     zone            rw   --           --           --        -- 
net0     duplex          r-   full         full         full      half,full 
net0     state           r-   up           up           up        up,down 
net0     adv_autoneg_cap rw   1            1            1         1,0 
net0     mtu             rw   1500         1500         1500      1500-16362 
net0     flowctrl        rw   no           no           bi        no,tx,rx,bi,
...                                                                  pfc,auto 

```
The DUPLEX mode tells you whether the interface can handle inbound and outbound
network traffic simultaneously. At half-duplex, the interface must switch between
the two modes.


### Working with IP Interfaces

properties of an interface:
```Shell
root@solaris-live:~# ipadm show-ifprop net0
IFNAME      PROPERTY        PROTO PERM CURRENT    PERSISTENT DEFAULT    POSSIBLE
net0        arp             ipv4  rw   on         --         on         on,off
net0        forwarding      ipv4  rw   off        --         off        on,off
net0        metric          ipv4  rw   0          --         0          --
net0        mtu             ipv4  rw   1500       --         1500       68-1500
net0        exchange_routes ipv4  rw   on         --         on         on,off
net0        usesrc          ipv4  rw   none       --         none       --
net0        forwarding      ipv6  rw   off        --         off        on,off
net0        metric          ipv6  rw   0          --         0          --
net0        mtu             ipv6  rw   1492       --         1500       1280-1500
net0        nud             ipv6  rw   on         --         on         on,off
net0        exchange_routes ipv6  rw   on         --         on         on,off
net0        usesrc          ipv6  rw   none       --         none       --
net0        group           ip    rw   --         --         --         --
net0        standby         ip    rw   off        --         off        on,off

```
IP Objects Supported by the ipadm Utility:

| ipadm Object Name | Type | Description |
| ------------- |:-------------:| -----:|
| addr | IP address | Defines static IPv4 or IPv6 address assignment |
| if | Data link interface | Describes a usable Layer 2 object |
| ip | IP interface | Provides an IPv4/IPv6 addressable object |
| ipmp | IP multipathing | Provides a failover group |
| vni | Virtual network interface | Emulates a legacy link interface |

To see the properties associated with an address object, use the ipadm showaddrprop
command:
```Shell
root@solaris-live:~# ipadm show-addr
ADDROBJ           TYPE     STATE        ADDR
lo0/v4            static   ok           127.0.0.1/8
net0/v4           dhcp     ok           10.0.0.42/24
net0/v4static     static   ok           192.168.0.100/24
lo0/v6            static   ok           ::1/128
net0/v6           addrconf ok           fe80::20c:29ff:fef6:43af/10
net0/v6           addrconf ok           2a00:1028:96c9:412e:20c:29ff:fef6:43af/64

root@solaris-live:~# ipadm show-addrprop net0/v4static
ADDROBJ           PROPERTY   PERM CURRENT         PERSISTENT      DEFAULT         POSSIBLE
net0/v4static     broadcast  r-   192.168.0.255   --              192.168.0.255   --
net0/v4static     deprecated rw   off             --              off             on,off
net0/v4static     prefixlen  rw   24              --              24              1-30,32
net0/v4static     private    rw   off             --              off             on,off
net0/v4static     reqhost    r-   --              --              --              --
net0/v4static     transmit   rw   on              --              on              on,off
net0/v4static     zone       rw   global          --              global          --
```

To create an IP interface, you need a data link that isn’t yet initialized as one: (net1 data-link already exist)
```Shell
$ sudo create-ip net1

```


To make it active,
you can add an address object to it, including an IP address and a name for the
address object:
```Shell
$ sudo ipadm create-addr -T static -a 10.0.2.41/8 net1/oca0
$ ipadm show-if
```

## Virtualizing

### Managing Virtual Data Links
To create a VNIC, you need two things: a physical link or etherstub to provide a
connection to a network and a name for the VNIC

Creating an etherstub and three VNIC over that etherstub:
```Shell
oot@solaris-live:~# dladm create-etherstub net1
root@solaris-live:~# ipadm show-if
IFNAME     CLASS    STATE    ACTIVE OVER
lo0        loopback ok       yes    --
net0       ip       ok       yes    --
root@solaris-live:~# dladm show-link
LINK                CLASS     MTU    STATE    OVER
net0                phys      1500   up       --
net1                etherstub 9000   unknown  --


root@solaris-live:~# dladm create-vnic -l net1 test1
root@solaris-live:~# dladm create-vnic -l net1 test2
root@solaris-live:~# dladm create-vnic -l net1 test3

root@solaris-live:~# dladm show-vnic
LINK                OVER              SPEED  MACADDRESS        MACADDRTYPE VIDS
test1               net1              40000  2:8:20:62:35:2b   random      0
test2               net1              40000  2:8:20:31:a1:1    random      0
test3               net1              40000  2:8:20:e6:93:2c   random      0

root@solaris-live:~# dladm show-link
LINK                CLASS     MTU    STATE    OVER
net0                phys      1500   up       --
net1                etherstub 9000   unknown  --
test1               vnic      9000   up       net1
test2               vnic      9000   up       net1
test3               vnic      9000   up       net1


```

### Managing Virtual IP Interfaces
From an IP layer perspective, a VNIC is just an object that can be plumbed as an IP
interface. The ipadm create-ip command makes no distinction among the Layer 2
virtual objects that behave as data links:

```Shell
root@solaris-live:~# ipadm create-ip test1
root@solaris-live:~# ipadm create-ip test2
root@solaris-live:~# ipadm create-ip test3

root@solaris-live:~# ipadm show-if
IFNAME     CLASS    STATE    ACTIVE OVER
lo0        loopback ok       yes    --
net0       ip       ok       yes    --
test1      ip       down     no     --
test2      ip       down     no     --
test3      ip       down     no     --

```

### Managing IP Address Objects
```Shell
root@solaris-live:~# ipadm create-addr -T static -a 192.168.20.20 test1/x1
root@solaris-live:~# ipadm create-addr -T static -a 192.168.25.25 test2
test2/v4
root@solaris-live:~# ping 192.168.20.255
192.168.20.255 is alive
root@solaris-live:~# ping 192.168.20.20
192.168.20.20 is alive

root@solaris-live:~# ipadm show-addr
ADDROBJ           TYPE     STATE        ADDR
lo0/v4            static   ok           127.0.0.1/8
net0/v4           dhcp     ok           10.0.0.42/24
net0/v4static     static   ok           192.168.0.100/24
test1/x1          static   ok           192.168.20.20/24
test2/v4          static   ok           192.168.25.25/24
lo0/v6            static   ok           ::1/128
net0/v6           addrconf ok           fe80::20c:29ff:fef6:43af/10
net0/v6           addrconf ok           2a00:1028:96c9:412e:20c:29ff:fef6:43af/64

```


```Shell
```


```Shell
```