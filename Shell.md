## Process same input multiple times

Use `tee` to duplicate the output to a file, and to stdout, and use [process substitution](https://www.gnu.org/software/bash/manual/html_node/Process-Substitution.html) to pass input to a separate pipeline as a file.

Example: List all files with "test" in the name, and print a count of them:
```
$ ls *test* | tee >(cat) | wc -l
test.json
test.txt
test.yaml
       3
```

This is also a good way to both output the result of a pipeline, and copy it to a separate variable:
```
$ ls *test* | tee >(cat) | read -d '' FILES
test.json
test.txt
test.yaml
$ echo $FILES
test.json
test.txt
test.yaml
```

## Sort file by line length

Use awk to print the length and the original line, and then sort on the first column,

```
$ cat <file> | awk '{ print length, $0 }' | sort -n 
```
[ref](https://stackoverflow.com/questions/5917576/sort-a-text-file-by-line-length-including-spaces)

## Escape string for interpolation in JSON or YAML

```
jq -R -s '.' < datafile
```


## Run command multiple times concurrently

Useful for running tests concurrently to reproduce flakes, as it allows more tests to be run and also adds load which can trigger flakiness.

```
$ for i in {1..20}; do echo $i; ./command-to-run & ; done; wait
```
