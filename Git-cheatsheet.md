## Update your master
```
git fetch upstream
git checkout master
git merge --ff-only upstream/master
```

## Create a new branch
```
git checkout master
git checkout -b _newBranch_
```

## Commit changes
```
git add .
git commit
```

## Push a new branch to the origin
```
git push origin _newBranch_
```

## Delete branch after merging to master
```
git checkout master
git branch -D _newBranch_
git push --delete origin _newBranch_
```

## Append changes to the commit(e.g. after changes required by a review)
```
git add .
git commit --amend
git push -f origin _newBranch_
```

## Rebase a branch to master (e.g. when resolving conflicts)
First, you need to update your master as described above.
Then:
```
git fetch upstream
git checkout _newBranch_
git rebase master
```

