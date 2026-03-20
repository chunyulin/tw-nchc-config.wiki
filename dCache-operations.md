## Concept
- PoolGroup: [ pool1, pool2, ... ], physical hardware, can be assigned to links
- Linkgroup: [ Link1, Link2, ... ], logical space
- SpaceToken write to LinkGroup 
<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/b058c7f3-3441-4524-90f6-84a1f86ee40c" />

## Add replicates
Initiate from the pool of files.
```
migration copy -target=pgroup:pgroup_zfs -pnfsid=<pnfsid1>,<pnfsid2>,...
``` 

## Add storage pool
### Add a local pool to a pgroup and assign the space to dteam:
Let's assume a pgroup belonging to a link group has existed. 
```
\c PoolManager
psu ls pgroup pg_scratch_good -l                    # check the current pgroup
psu removefrom pgroup pg_scratch_good tvol_disk6    # Remove the previous pool
psu addto      pgroup pg_scratch_good localpool     # Add pool to be test
```

And assuming a space has researved:
```
> \c SpaceManager
> ls spaces
TOKEN LINKGROUP                     RETENTION LATENCY      ALLO              USED              FREE               SIZE DESCRIPTION
11    lg_scratch_good               REPLICA   ONLINE          0 +            7620 +      9999992380 =      10000000000 DTEAM_disk6
```
If not, reserve a space:
```
> ls link groups
FLAGS   CNT         RESVD             AVAIL               FREE             UPDATED NAME
-orc:no 0               0 +  90879894880256 =   90879894880256 2026-03-10 23:23:55 lg_evaluating
-orc:no 3    500000000000 +   -500000000000 =                0 2026-03-10 23:23:55 linkGroup_scratch
-orc:no 4 517186256886590 + 826975192751506 = 1344161449638096 2026-03-10 23:23:55 spacemanager_linkGroup_pool01
> reserve space -al=online -desc=TEMP -lg=lg_evaluating -rp=replica 20T
13 voGroup:null voRole:null retentionPolicy:REPLICA accessLatency:ONLINE linkGroupId:6 size:20000000000000 created:Tue Mar 10 23:25:35 CST 2026 lifetime:-1ms expiration:NEVER description:TEMP state:RESERVED used:0 allocated:0 files:null
```

Assign the WriteToken as the researved space tag for target folder:
```
# chimera lstag /dteam/good
Total: 1
WriteToken

# chimera readtag /dteam/good  WriteToken
11
```
 
Add a new space and then write token:
```
> \c SpaceManager
> reserve space -al=online -desc=WLCG -lg=linkGroup_scratch -rp=replica 5G\
> \q
# chimera writetag /wlcg WriteToken 12
```
