
## Sort file by line length

Use awk to print the length and the original line, and then sort on the first column,

```
$ cat <file> | awk '{ print length, $0 }' | sort -n 
```
[ref](https://stackoverflow.com/questions/5917576/sort-a-text-file-by-line-length-including-spaces)