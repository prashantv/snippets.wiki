## Load a CSV file into SQLite

Using `.import`, we can import a CSV file, which uses the first row to determine column names.
The destination table is auto-created.
```
$ sqlite3
> .mode csv
> .import alerts.csv alerts
> .schema alerts
CREATE TABLE IF NOT EXISTS "alerts"(
"Date" TEXT, "Alert Type" TEXT, "Address" TEXT, "User" TEXT);
```

A table can also be manually created with custom column names, and 
```
$ sqlite3
> create table alerts(date,type,address,user);
> .mode csv
> .import --skip 1 alerts.csv alerts # skip the header row
```

For one-line queries on CSVs, see [one-line CSV operations](https://til.simonwillison.net/sqlite/one-line-csv-operations)