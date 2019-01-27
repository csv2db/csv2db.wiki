# Loading a single CSV file into a database table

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

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-file.csv \
    -o oracle \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d MYORACLEPDB1
```

# Loading all CSV files from a directory into a database table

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

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-files \
    -o oracle \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d MYORACLEPDB1
```

# Loading some CSV files from a directory into a database table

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

Example:

```bash
$ ./csv2db load \
    -f ~/my-csv-files/bike*2019*.csv \
    -o oracle \
    -t STAGING \
    -u gerald \
    -p supersecret \
    -m dbserver1 \
    -d MYORACLEPDB1
```