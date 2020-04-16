# Examples

* [Loading a single CSV file into a database table](#loading-a-single-csv-file-into-a-database-table)
* [Loading all CSV files from a directory into a database table](#loading-all-csv-files-from-a-directory-into-a-database-table)
* [Loading some CSV files from a directory into a database table](#loading-some-csv-files-from-a-directory-into-a-database-table)

# Loading a single CSV file into a database table

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-file.csv \
    -o mysql \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d mydb
```

Syntax:

```bash
$ ./csv2db load \
    -f CSV_FILE \
    -o DATABASE_TYPE \
    -t MY_TABLE \
    -u DATABASE_USER \
    -p DATABASE_USER_PASSWORD \
    -m DATABASE_HOST \
    -d DATABASE_NAME
```
# Loading all CSV files from a directory into a database table

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-files \
    -o mysql \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d mydb
```

Syntax:

```bash
$ ./csv2db load \
    -f DIRECTORY \
    -o DATABASE_TYPE \
    -t MY_TABLE \
    -u DATABASE_USER \
    -p DATABASE_USER_PASSWORD \
    -m DATABASE_HOST \
    -d DATABASE_NAME
```

# Loading some CSV files from a directory into a database table

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-files/bike*2019*.csv \
    -o mysql \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d mydb
```

Syntax:

```bash
$ ./csv2db load \
    -f DIRECTORY/FILE_PATTERN \
    -o DATABASE_TYPE \
    -t MY_TABLE \
    -u DATABASE_USER \
    -p DATABASE_USER_PASSWORD \
    -m DATABASE_HOST \
    -d DATABASE_NAME
```