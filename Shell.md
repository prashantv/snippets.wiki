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

Use `jq` with `--arg` to pass a string that's not safe to directly interpolate (e.g., contains newlines or quotes)

```
# multi-line string that we want a quoted string for JSON interpolation
$ cat out
foo
bar

$ echo {} | jq --arg message "$(cat out)" '{message: $message} | .message'
"foo\nbar"
```