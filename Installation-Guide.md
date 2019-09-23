# Welcome to the csv2db Installation Guide

## Table of Contents
### [Supported databases](#supported-databases-1)  
### [Prerequisites](#prerequisites-1)  
### [Installing csv2db on Mac OS X and Linux](#installing-csv2db-on-mac-os-x-and-linux-1)  
#### [Installing Python](#installing-python-1)  
#### [Installing csv2db](#installing-csv2db-1)  
#### [Installing the database driver(s)](#installing-the-database-drivers-1)  
##### [Installing the Oracle Database driver](#installing-the-oracle-database-driver-1)
##### [Installing the MySQL driver](#installing-the-mysql-driver-1)
##### [Installing the PostgreSQL driver](#installing-the-postgresql-driver-1)
##### [Installing the SQL Server driver](#installing-the-sql-server-driver-1)
##### [Installing the Db2 driver](#installing-the-db2-driver-1)
### [Installing csv2db on Windows](#installing-csv2db-on-windows-1)

`csv2db` is written in [Python](https://www.python.org/) and can therefore run on any platform that supports Python 3.6 and later.

# Supported databases

* [Oracle Database](https://www.oracle.com/database/technologies/)
* [MySQL](https://www.mysql.com/)
* [PostgreSQL](https://www.postgresql.org/)
* [SQL Server](https://www.microsoft.com/en-us/sql-server/)
* [Db2](https://www.ibm.com/products/db2-database)

# Prerequisites

* [Python 3.6+](https://www.python.org/downloads/)
* [cx_Oracle](https://pypi.org/project/cx_Oracle/) 7.0.0+ for Oracle Database support
* [mysql-connector-python](https://pypi.org/project/mysql-connector-python/) 8.0.13+ for MySQL support
* [psycopg2-binary](https://pypi.org/project/psycopg2-binary/) 2.7.6.1+ for PostgreSQL support
* [pymssql](https://pypi.org/project/pymssql/) version 2.1.4+
* [ibm_db](https://pypi.org/project/ibm_db/) 2.0.9+ for Db2 support

# Installing csv2db on Mac OS X and Linux

## Installing Python

First make sure that you have Python installed. You can do this by just typing `python --version` in a terminal window. Depending on your setup Python 3 might be installed as either `python3` or `python3.N` where N is the number of the MINOR release, for example `python3.6` or `python3.7`.

```bash
$ python3.7 --version
Python 3.7.0
```
If Python is not installed, meaning the terminal doesn't show an output similar to this, please go ahead and download and install it from [python.org](https://www.python.org/downloads/mac-osx/)

If you happen to be an advanced user we recommend [Installing Python 3 on Mac OS X](https://docs.python-guide.org/starting/install3/osx/) or [Installing Python 3 on Linux](https://docs.python-guide.org/starting/install3/linux/) from the Hitchhiker's Guide to Python.

## Installing csv2db

You can install csv2db in two ways. If you happen to have `git` on your machine, you can just clone this Git repository:

```bash
$ git clone https://github.com/csv2db/csv2db
Cloning into 'csv2db'...
remote: Enumerating objects: 183, done.
remote: Counting objects: 100% (183/183), done.
remote: Compressing objects: 100% (85/85), done.
remote: Total 183 (delta 89), reused 169 (delta 75), pack-reused 0
Receiving objects: 100% (183/183), 35.24 KiB | 7.05 MiB/s, done.
Resolving deltas: 100% (89/89), done.
$ cd csv2db/
$ ./csv2db -h
usage: csv2db [-h] {generate,gen,load,lo} ...

A DB loader for CSV files.
Version: 1.4.0
(c) Gerald Venzl

positional arguments:
  {generate,gen,load,lo}
    generate (gen)      Prints a CREATE TABLE SQL statement to create the
                        table and columns based on the header row of the CSV
                        file(s).
    load (lo)           Loads the data from the CSV file(s) into the database.

optional arguments:
  -h, --help            show this help message and exit
$
```
If you don't have `git` you can just download the [latest release of `csv2db` from GitHub](https://github.com/csv2db/csv2db/releases/latest) and unzip it.

```bash
$ unzip csv2db-1.4.0.zip
Archive:  csv2db-1.4.0.zip
69576b8f83ed7846582b8a635dba23dba92d4fee
   creating: csv2db-1.4.0/
  inflating: csv2db-1.4.0/.gitignore
  inflating: csv2db-1.4.0/CHANGELOG.md
  inflating: csv2db-1.4.0/LICENSE
  inflating: csv2db-1.4.0/README.md
  inflating: csv2db-1.4.0/csv2db
  inflating: csv2db-1.4.0/icon.txt
  inflating: csv2db-1.4.0/icon_transparent_1000x1000.png
  inflating: csv2db-1.4.0/icon_transparent_500x150.png
  inflating: csv2db-1.4.0/icon_white_1000x1000.png
  inflating: csv2db-1.4.0/icon_white_500x150.png
   creating: csv2db-1.4.0/src/
   creating: csv2db-1.4.0/src/python/
  inflating: csv2db-1.4.0/src/python/config.py
  inflating: csv2db-1.4.0/src/python/csv2db.py
  inflating: csv2db-1.4.0/src/python/functions.py
   creating: csv2db-1.4.0/test/
   creating: csv2db-1.4.0/test/python/
  inflating: csv2db-1.4.0/test/python/unit_tests.py
   creating: csv2db-1.4.0/test/resources/
  inflating: csv2db-1.4.0/test/resources/201811-citibike-tripdata.csv
 extracting: csv2db-1.4.0/test/resources/201811-citibike-tripdata.csv.gz
  inflating: csv2db-1.4.0/test/resources/201811-citibike-tripdata.csv.zip
  inflating: csv2db-1.4.0/test/resources/201812-citibike-tripdata.psv
  inflating: csv2db-1.4.0/test/resources/201812-citibike-tripdata.tsv
   creating: csv2db-1.4.0/test/resources/bad/
  inflating: csv2db-1.4.0/test/resources/bad/201811-citibike-tripdata-bad-data.csv
 extracting: csv2db-1.4.0/test/resources/bad/201811-citibike-tripdata-empty.csv
 extracting: csv2db-1.4.0/test/resources/bad/201811-citibike-tripdata-invalid.csv.zip
$ cd cd csv2db-1.4.0
$ ./csv2db -h
usage: csv2db [-h] {generate,gen,load,lo} ...

The CSV command line loader.
Version: 1.4.0
(c) Gerald Venzl

positional arguments:
  {generate,gen,load,lo}
    generate (gen)      Prints a CREATE TABLE SQL statement to create the
                        table and columns based on the header row of the CSV
                        file(s).
    load (lo)           Loads the data from the CSV file(s) into the database.

optional arguments:
  -h, --help            show this help message and exit
$
```

## Installing the database driver(s)
You **only** need to install the driver(s) for the databases that you want to load data into.
This can be done by using the Python built-in `pip` module. For the individual driver installations, see below.

### Installing the Oracle Database driver
The Oracle Database driver requires the [Oracle Instant Client](https://www.oracle.com/technetwork/database/database-technologies/instant-client/overview/index.html) libraries to be present in `~/lib`.
```bash
$ mkdir ~/lib
$ cd ~/lib
$ mv ~/Downloads/instantclient-basic-macos.x64-19.3.0.0.0dbru.zip ~/lib/
$ unzip instantclient-basic-macos.x64-19.3.0.0.0dbru.zip
$ mv instantclient_19_3/* .
$ rm -r instantclient-basic-macos.x64-12.2.0.1.0.zip instantclient_19_3/
```
Once in place, you can install the Python driver itself:
```bash
$ python3 -m pip install cx_Oracle --user
Collecting cx_Oracle
Installing collected packages: cx-Oracle
Successfully installed cx-Oracle-7.2.2
$
```

See the [cx_Oracle Installation Guide](https://cx-oracle.readthedocs.io/en/latest/installation.html#installing-cx-oracle-on-macos) for further information.

### Installing the MySQL driver
```bash
$ python3 -m pip install mysql-connector-python --user
Collecting mysql-connector-python
  Downloading https://files.pythonhosted.org/packages/ec/ce/0edafa96159f1035add21f1834a50ac89b1cbdc913b698c5e3faca0de82c/mysql_connector_python-8.0.14-cp37-cp37m-macosx_10_13_x86_64.whl (3.5MB)
    100% |████████████████████████████████| 3.5MB 3.2MB/s
Requirement already satisfied: protobuf>=3.0.0 in /usr/local/lib/python3.7/site-packages (from mysql-connector-python) (3.6.1)
Requirement already satisfied: six>=1.9 in /usr/local/lib/python3.7/site-packages (from protobuf>=3.0.0->mysql-connector-python) (1.12.0)
Requirement already satisfied: setuptools in /usr/local/lib/python3.7/site-packages (from protobuf>=3.0.0->mysql-connector-python) (40.2.0)
Installing collected packages: mysql-connector-python
Successfully installed mysql-connector-python-8.0.14
$
```

### Installing the PostgreSQL driver

```bash
$ python3 -m pip install psycopg2-binary --user
Collecting psycopg2-binary
  Using cached https://files.pythonhosted.org/packages/fe/df/933e81c7fa95a915a9d67bd5736963a99513568f82cfc937c76d0d6f3414/psycopg2_binary-2.7.6.1-cp37-cp37m-macosx_10_6_intel.macosx_10_9_intel.macosx_10_9_x86_64.macosx_10_10_intel.macosx_10_10_x86_64.whl
Installing collected packages: psycopg2-binary
Successfully installed psycopg2-binary-2.7.6.1
$
```

### Installing the SQL Server driver
The `pymssql` driver uses the [`FreeTDS`](https://www.freetds.org/) protocol. On Mac OS X only, this protocol needs to be installed first before installing the driver. If you happen to run on Linux, you can skip this step:

```bash
$ brew install freetds
==> Downloading https://homebrew.bintray.com/bottles/freetds-1.1.15_1.high_sierra.bottle.tar.gz
Already downloaded: /Users/gvenzl/Library/Caches/Homebrew/downloads/127cf28861035e48162898fce86cca291975b2d15822565e5171d12b40ac247e--freetds-1.1.15_1.high_sierra.bottle.tar.gz
==> Pouring freetds-1.1.15_1.high_sierra.bottle.tar.gz
🍺  /usr/local/Cellar/freetds/1.1.15_1: 2,141 files, 13.1MB
$
```

Once installed, or when on Linux, install the SQL Server driver:

```bash
$ python3 -m pip install pymssql
Collecting pymssql
Installing collected packages: pymssql
Successfully installed pymssql-2.1.4
$ 
```
See the [pymssql Installation documentation](http://pymssql.org/en/stable/) for further information.

### Installing the Db2 driver
```bash
$ python3 -m pip install ibm_db --user
Collecting ibm_db
  Using cached https://files.pythonhosted.org/packages/3f/61/389c6decacfed61c2724005b8c2be61f2c699f731b53af13517e5a0e6e98/ibm_db-2.0.9.tar.gz
Building wheels for collected packages: ibm-db
  Running setup.py bdist_wheel for ibm-db ... done
  Stored in directory: /Users/gvenzl/Library/Caches/pip/wheels/ef/89/0f/54c86862cc233535d07492a6f58ad5905e9bf922fb27e72a68
Successfully built ibm-db
Installing collected packages: ibm-db
Successfully installed ibm-db-2.0.9
$
```

# Installing csv2db on Windows

## HELP WANTED!