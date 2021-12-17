## Ensure `upstream` remote
```
git remote add upstream git@github.com:acme-corp-tech/brick-upstream.git
git fetch upstream
```


## Contributing to upstream

Create a branch from `upstream/master`, then merge changes from `origin/master` (github.com/acme-corp-tech/brick).

```
git merge origin/master --squash --no-commit
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/brick|bool64/brick|g"
```

Commit and push a branch to `upstream`, then create a pull request to `github.com/bool64/brick`.

## Merging upstream

Create a branch from `origin/master`.
```
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/brick|bool64/brick|g"
commit -m "Rename lib"
git fetch upstream
git merge upstream/master
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|bool64/brick|acme-corp-tech/brick|g"
commit -m "Rename lib"
```

Push the branch and create a pull request, merge it with merge commit to preserve history.