
## Flattened JSON with paths (Greppable JSON)

Use [gron](https://github.com/tomnomnom/gron) to convert a JSON file into a flattened format,
```
$ cat test.json | jq -r .
{
  "repo": {
    "id": "prashantv/foo",
    "name": "Foo"
  },
  "type": "public"
}

$ gron test.json
json = {};
json.repo = {};
json.repo.id = "prashantv/foo";
json.repo.name = "Foo";
json.type = "public";
```

A similar output can be achieved with jq:
```
$ jq <test.json -r --stream '(.[0] | join(",")) + "=" + (.[1])'
repo,id=prashantv/foo
repo,name=Foo
repo,name=
type=public
type=
```

## Flattened YAML with paths (Greppable YAML)

Use [yq](https://mikefarah.gitbook.io/yq/) (version 4).
```
$ yq eval -o=p test.yaml
repo.id = prashantv/foo
repo.name = Foo
type = public
```

## YAML to JSON

Use [gojq](https://github.com/itchyny/gojq) to convert YAML to JSON (and run any jq filters):
```
$ cat test.yaml | gojq --yaml-input
{
  "repo": {
    "id": "prashantv/foo",
    "name": "Foo"
  },
  "type": "public"
}
```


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