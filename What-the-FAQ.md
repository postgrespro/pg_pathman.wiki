### I've encountered a bug, what do I do?

Create an [issue](https://github.com/postgrespro/pg_pathman/issues) and describe your problem. Here's what we expect to see:

* A short description;
* PostgreSQL + pg_pathman's versions;
* Reproduction steps (i.e. partitioning scheme, set of executed commands, settings);


### Is pg_pathman free?

Yes. It's open source, and it's published under [the PostgreSQL license](https://github.com/postgrespro/pg_pathman/blob/master/LICENSE).


### How do I view all partitions?

```plpgsql
/* execute me! */
select * from pathman_partition_list;
```


### Does `COPY FROM/TO` work?

Yes. We redirect input of `COPY FROM` to corresponding partitions. `COPY TO` returns all rows.


### Will pg_pathman work with **N** partitions?

It depends. We've tested a table with 100K+ partitions, and it works fine, since we have several caches (dispatch cache, bounds cache and some others).


### I can't build pg_pathman on Ubuntu / Fedora etc. There are missing dependencies (e.g. `libkrb5-dev`).

See [this](https://github.com/postgrespro/pg_pathman/issues/78) and [this](https://github.com/postgrespro/pg_pathman/issues/88).


### Can I specify custom names for partitions?

Yes, you can do it by setting your custom callback. Callback is a function which would fire every time a new partition is created. Check out [this article](https://zilder.github.io/blog/2017/03/01/user-defined-partition-names-in-pg_pathman/) for more information and examples.