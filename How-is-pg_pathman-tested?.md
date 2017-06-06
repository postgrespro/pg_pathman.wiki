### Introduction

In order to test pg_pathman, we use several facilities:

* [Travis CI](https://travis-ci.org/postgrespro/pg_pathman);
* [Codecov.io](https://codecov.io/gh/postgrespro/pg_pathman);
* [In-house build farm](https://github.com/PGBuildFarm);

### Travis CI

Travis CI runs a group of [regression tests](https://github.com/postgrespro/pg_pathman/tree/master/sql), [testgres-based tests](https://github.com/postgrespro/pg_pathman/tree/master/tests/python), and also a small [cmocka-based test](https://github.com/postgrespro/pg_pathman/tree/master/tests/cmocka) for a subsystem that's crucial for partition pruning. We build pg_pathman against PostgreSQL 9.5, 9.6 and 10. For static code analysis we use [Clang Static Analyzer](http://clang-analyzer.llvm.org/) and [Cppcheck](https://github.com/danmar/cppcheck) (`-std=c89`).

### Codecov.io

This tool allows us to measure code coverage in order to improve existing tests and write new ones.

### PGBuildFarm

In-house PGBuildFarm facility is used to run pg_pathman in various configurations (Ubuntu, Debian, Fedora, Astra, Solaris and so on), which helps us in finding treacherous bugs that were able to hide from Travis CI.