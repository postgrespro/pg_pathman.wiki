Here's a list of tools that have been tested with pg_pathman:

* ## [pg_dump](https://www.postgresql.org/docs/current/static/app-pgdump.html)

> **Important:** If you use pg_pathman 1.4.7 and older, you should disable [`pg_pathman.override_copy`](https://github.com/postgrespro/pg_pathman/wiki/Global-settings-(GUC)#pg_pathmanoverride_copy) before dumping a database. Otherwise produced dump file will contain duplicate rows.

```bash
# dump whole database 'db'
pg_10/bin/pg_dump db -Fc > db_dump.bin

# restore database 'db' to 'db_copy'
pg_restore -d db_copy db_dump.bin
```


* ## [pg_basebackup](https://www.postgresql.org/docs/current/static/app-pgbasebackup.html)

```bash
# backup whole cluster in tar format
pg_basebackup -D db_backup -Ft -z -P
```


* ## [pg_repack](https://github.com/reorg/pg_repack)

pg_repack is a PostgreSQL extension which lets you remove bloat from tables and indexes, and optionally restore the physical order of clustered indexes. Unlike CLUSTER and VACUUM FULL it works online, without holding an exclusive lock on the processed tables during processing. pg_repack is efficient to boot, with performance comparable to using CLUSTER directly.

To repack a whole database, use `-C pg_pathman` option:

```plpgsql
create extension pg_pathman;
create extension pg_repack;

create table a(id int primary key not null);
select create_range_partitions('a', 'id', 1, 10, 4);

create table b(id int primary key not null);
select create_hash_partitions('b', 'id', 3);
```

```bash
# repack all tables of database 'db'
pg_repack db -C pg_pathman
INFO: repacking table "a"
INFO: repacking table "a_1"
INFO: repacking table "a_2"
INFO: repacking table "a_3"
INFO: repacking table "a_4"
INFO: repacking table "b"
INFO: repacking table "b_0"
INFO: repacking table "b_1"
INFO: repacking table "b_2"
```

Otherwise pg_repack will deadlock on table `pathman_config`:

```bash
# repack all tables of database 'db'
pg_repack db
INFO: repacking table "pathman_config"
..... # nothing happens at all
```

To repack a single partitioned table, use `-I` option:

```plpgsql
create extension pg_pathman;
create extension pg_repack;

/* create a table partitioned by hash */
create table pt (id int primary key not null);
select create_hash_partitions('pt', 'id', 4);
```

```bash
# repack table 'pt' of database 'db'
pg_repack db -I pt
INFO: repacking table "pt"
INFO: repacking table "pt_0"
INFO: repacking table "pt_1"
INFO: repacking table "pt_2"
INFO: repacking table "pt_3"
```