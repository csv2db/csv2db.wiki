# Welcome to the csv2db Installation Guide

`csv2db` is written in [Python](https://www.python.org/) and can therefore run on any platform that supports Python 3.6 and later.

`csv2db` supports following databases:

* [Oracle Database](https://www.oracle.com/database/technologies/)
* [MySQL](https://www.mysql.com/)
* [PostgreSQL](https://www.postgresql.org/)
* [Db2](https://www.ibm.com/products/db2-database)

# Prerequisites

* [Python 3.6+](https://www.python.org/downloads/)
* [cx_Oracle](https://pypi.org/project/cx_Oracle/) 7.0.0+ for Oracle Database support
* [mysql-connector-python](https://pypi.org/project/mysql-connector-python/) 8.0.13+ for MySQL support
* [psycopg2-binary](https://pypi.org/project/psycopg2-binary/) 2.7.6.1+ for PostgreSQL support
* [ibm_db](https://pypi.org/project/ibm_db/) 2.0.9+ for Db2 support

# Installing csv2db on Mac OS X

## Installing Python

First make sure that you have Python installed. You can do this by just typing `python --version` in a terminal window. Depending on your setup Python 3 might be installed as either `python3` or `python3.N` where N is the number of the MINOR release, for example `python3.6` or `python3.7`.

```shell
$ python3.7 --version
Python 3.7.0
```
If Python is not installed, meaning the terminal doesn't show an output similar to this, please go ahead and download and install it from [python.org](https://www.python.org/downloads/mac-osx/)

If you happen to be an advanced user we recommend [Installing Python 3 on Mac OS X](https://docs.python-guide.org/starting/install3/osx/) from the Hitchhiker's Guide to Python.

## Installing csv2db

You can install csv2db in two ways. If you happen to have `git` on your machine, you can just clone this Git repository:

```shell
$ git clone https://github.com/gvenzl/csv2db
Cloning into 'csv2db'...
remote: Enumerating objects: 183, done.
remote: Counting objects: 100% (183/183), done.
remote: Compressing objects: 100% (85/85), done.
remote: Total 183 (delta 89), reused 169 (delta 75), pack-reused 0
Receiving objects: 100% (183/183), 35.24 KiB | 7.05 MiB/s, done.
Resolving deltas: 100% (89/89), done.
$ cd csv2db/
$
```
If you don't have `git` you can just download the [latest release of `csv2db` from GitHub](https://github.com/gvenzl/csv2db/releases/latest) and unzip it.

```shell
$ unzip csv2db-1.1.0.zip
Archive:  csv2db-1.1.0.zip
203f9542d863a93ee956688f018a6f26ea6ffec9
   creating: csv2db-1.1.0/
  inflating: csv2db-1.1.0/.gitignore
  inflating: csv2db-1.1.0/CHANGELOG.md
  inflating: csv2db-1.1.0/LICENSE
  inflating: csv2db-1.1.0/README.md
  inflating: csv2db-1.1.0/csv2db
   creating: csv2db-1.1.0/src/
   creating: csv2db-1.1.0/src/python/
  inflating: csv2db-1.1.0/src/python/config.py
  inflating: csv2db-1.1.0/src/python/csv2db.py
  inflating: csv2db-1.1.0/src/python/functions.py
   creating: csv2db-1.1.0/test/
   creating: csv2db-1.1.0/test/python/
  inflating: csv2db-1.1.0/test/python/unit_tests.py
   creating: csv2db-1.1.0/test/resources/
  inflating: csv2db-1.1.0/test/resources/201811-citibike-tripdata.csv
 extracting: csv2db-1.1.0/test/resources/201811-citibike-tripdata.csv.gz
  inflating: csv2db-1.1.0/test/resources/201811-citibike-tripdata.csv.zip
$ cd csv2db-1.1.0
$
```

## Installing the database driver
You only need to install the driver(s) for the databases that you want to load data into.
The installation is easiest performed using `pip`.
If you do not have `pip` installed, please see the [pip installation instructions](https://pip.pypa.io/en/stable/installing/).

### Installing the Oracle Database driver


# Installing csv2db on Linux

# Installing csv2db on Windows
