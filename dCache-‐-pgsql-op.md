### Sync chimera pool name after manually changing the pool name in pool's layout
```
psql -U postgres chimera  <<EOF
UPDATE t_locationinfo SET ilocation = 'disk4-pool01_008' WHERE ilocation = 'pool01_008';
UPDATE t_locationinfo SET ilocation = 'disk4-pool01_009' WHERE ilocation = 'pool01_009';
\q
EOF
```

### Check dCache DB
```
# psql -U postgres
\l                     # list all units/database
\c billing             # select a database
\dt+ (*)               # show all table detail info in the database
truncate billinginfo   # clear billing data to reduce DB size
```

Apparently, there are three inodes type here(?):
```
chimera=# select itype, count(*) from t_inodes group by itype ;
 itype |  count
-------+---------
 16384 | 1473575
 32768 | 2775503
 40960 |       1
(3 rows)
```

### Dump/Restore DB
- In-place upgrade using pg_upgrade (Need install both version).
- A full dump before the upgrade is advisable.
```
pg_dumpall > DUMP
psql -X-f DUMP postgres
```