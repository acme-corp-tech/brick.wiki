```
git merge origin/master --squash --no-commit
find . -name .git -prune -o -type f -not -name run_me.sh -print0 | xargs -0 perl -i -pe "s|acme-corp-tech/brick|bool64/brick|g"
```