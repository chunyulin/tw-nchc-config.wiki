## Check dCache DB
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