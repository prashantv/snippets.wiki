## Search through historical patches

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

## Use a local cache for faster clones

Espeically useful in CI: https://randyfay.com/content/reference-cache-repositories-speed-clones-git-clone-reference

```
# Create the reference
$ git clone --mirror git@github.com:prashantv/repo ~/.gitcache/repo

# Clone with the reference repo
$ git clone --reference ~/.gitcache/repo git@github.com:prashantv/repo
```

## Ignore local changes to a specific file

```
$ git update-index --skip-worktree <file>
```

This file will no longer be part of `git diff`, or be reset across branch switches.

## Faster clone when there's large blobs in history

Downloads blobs on-demand instead of all blobs at once. Retains full history.

```
$ git clone with --filter=blob:none
```


## Blame ignoring whitespace and track across moves

```
$ git blame -w -C -C -C
```

