

See disks:
```bash
# format
AVAILABLE DISK SELECTIONS:
       0. c2t0d0 <SUN72G cyl 14087 alt 2 hd 24 sec 424>
          /pci@1c,600000/scsi@2/sd@0,0
       1. c2t1d0 <SUN72G cyl 14087 alt 2 hd 24 sec 424>
          /pci@1c,600000/scsi@2/sd@1,0
       2. c2t2d0 <SUN146G cyl 14087 alt 2 hd 24 sec 848>
          /pci@1c,600000/scsi@2/sd@2,0
       3. c2t3d0 <SUN146G cyl 14087 alt 2 hd 24 sec 848>
          /pci@1c,600000/scsi@2/sd@3,0
Specify disk (enter its number): 
```
CTRL+C to exit

Displaying Disk Slice Information

```bash
Searching for disks...done
Specify disk (enter its number):3
Selecting c2t3d0
format> partition
partition> print
Current partition table (c2t3d0):
Total disk cylinders available: 14087 + 2 (reserved cylinders)

Part      Tag    Flag     Cylinders         Size            Blocks
  0       root    wm       0 - 14086      136.71GB    (14087/0/0) 286698624
  1       swap    wu       0                0         (0/0/0)             0
  2     backup    wu       0 - 14086      136.71GB    (14087/0/0) 286698624
  3 unassigned    wm       0                0         (0/0/0)             0
  4 unassigned    wm       0                0         (0/0/0)             0
  5 unassigned    wm       0                0         (0/0/0)             0
  6        usr    wm       0                0         (0/0/0)             0
  7 unassigned    wm       0                0         (0/0/0)             0
partition> q
format> q
```

Creating ZFS Storage Pools
```bash
zpool create tank c1t0d0 c1t1d0  //create pool called tank consisting of two disk
zpool create tank mirror c1d0 c2d0  //create mirror pool called tank
```

EXAMPLE:
```bash
root@solaris-live:/prod# zpool create vpool mirror  c2t1d0 c2t2d0
root@solaris-live:/prod# zpool list
NAME    SIZE  ALLOC   FREE  CAP  DEDUP  HEALTH  ALTROOT
rpool  15.6G  7.90G  7.72G  50%  1.00x  ONLINE  -
vpool  3.97G   152K  3.97G   0%  1.00x  ONLINE  -
root@solaris-live:/prod# zpool status
  pool: rpool
 state: ONLINE
  scan: none requested
config:

	NAME      STATE     READ WRITE CKSUM
	rpool     ONLINE       0     0     0
	  c2t0d0  ONLINE       0     0     0

errors: No known data errors

  pool: vpool
 state: ONLINE
  scan: none requested
config:

	NAME        STATE     READ WRITE CKSUM
	vpool       ONLINE       0     0     0
	  mirror-0  ONLINE       0     0     0
	    c2t1d0  ONLINE       0     0     0
	    c2t2d0  ONLINE       0     0     0

errors: No known data errors

```
Adding, removing disks from pool
```bash
root@solaris-live:/prod# zpool add vpool c2t3d0
vdev verification failed: use -f to override the following errors:
mismatched replication level: pool uses mirror and new vdev is disk
Unable to build pool from specified devices: invalid vdev configuration
root@solaris-live:/prod# zpool add -f vpool c2t3d0
root@solaris-live:/prod# zpool status vpool
  pool: vpool
 state: ONLINE
  scan: none requested
config:

	NAME        STATE     READ WRITE CKSUM
	vpool       ONLINE       0     0     0
	  mirror-0  ONLINE       0     0     0
	    c2t1d0  ONLINE       0     0     0
	    c2t2d0  ONLINE       0     0     0
	  c2t3d0    ONLINE       0     0     0

errors: No known data errors

```
And now remove disk c2t2d0 from pool (can only detach the disk which is replicated):
    
```bash
root@solaris-live:/prod# zpool detach vpool c2t2d0
root@solaris-live:/prod# zpool status vpool
  pool: vpool
 state: ONLINE
  scan: none requested
config:

	NAME      STATE     READ WRITE CKSUM
	vpool     ONLINE       0     0     0
	  c2t1d0  ONLINE       0     0     0
	  c2t3d0  ONLINE       0     0     0

errors: No known data errors

```

Replacing devices
```bash
root@solaris-live:/prod# zpool replace vpool c2t1d0 c2t2d0
root@solaris-live:/prod# zpool status vpool
  pool: vpool
 state: ONLINE
  scan: resilvered 62.5K in 0h0m with 0 errors on Wed Jan  6 13:58:08 2016
config:

	NAME      STATE     READ WRITE CKSUM
	vpool     ONLINE       0     0     0
	  c2t2d0  ONLINE       0     0     0
	  c2t3d0  ONLINE       0     0     0

errors: No known data errors
```

Destroying pool
```sh
root@solaris-live:~# zpool destroy vpool
root@solaris-live:~# zpool status vpool
cannot open 'vpool': no such pool

```