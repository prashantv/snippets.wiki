## Search through history to find something added/removed

```
# List the commit
$ git log -G <regex>

# Show the patch
$ git log -p -G <regex>
```

`-G` documentation:
> Look for differences whose patch text contains added/removed lines that match <regex>.

Related: `git pickaxe`.