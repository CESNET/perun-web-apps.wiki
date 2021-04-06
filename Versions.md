## New minor version


0. Pre-check
* check in `package.json` if the version is correct(=the version is the same as in production), if not you must upgrade it manually
* run command `ng lint` on master branch
1. Create new branch
```
 git fetch upstream
 git checkout master  
 git merge --ff-only upstream/master
 git checkout -b release3_2
```
2. Run the npm scripts
```
npm version [major/minor/patch]
```
3. Push the new branch to upstream
```
git push --set-upstream upstream release3_2
```
4. Switch production to the new version
```
git fetch upstream
git branch -f production release3_2
git checkout production
git push -f upstream
```
5. Push tag with the new version
```
git push upstream --tags
```
6. On the releases page, edit the description of the new tag.