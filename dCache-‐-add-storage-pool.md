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
