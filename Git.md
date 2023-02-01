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

## Delete merged branches
```
# List remote branches that can be removed
$ git remote prune origin --dry-run | sed 's/.*origin\///g'

# Delete the local branch and remote branch
$ for branch in $(!!); do
  git branch -D $b 
  git branch -r --delete origin/$b
done
```
