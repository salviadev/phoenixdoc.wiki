## Workflows Git
* [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
* [GitHub Flow](https://guides.github.com/introduction/flow/)

## Workflow Git Accession

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/git/Workflow%20Accession.svg)

### Create tag 1.0.0
```
git checkout master

// Create a file readme.txt 
-------readme.txt---------
initial commit
--------------------------
// Add file to master
git add readme.txt
// Commit
git commit -a -m "Initialization"
// Push
git push
// Create tag
git tag 1.0.0
git push origin 1.0.0
```

### Create branch `1.0.0-release`
```
git checkout master
// Create branch from tag 1.0.0
git branch 1.0.0-release 1.0.0
// Switch to branch
git checkout 1.0.0-release
// Push branch
git push -u origin 1.0.0-release
```

### Commit in branch `1.0.0-release`
```
git checkout 1.0.0-release
// Edit file readme.txt 
-------readme.txt---------
initial commit
First commit in 1.0.0-release
--------------------------
// Commit
git commit -a -m "First commit in 1.0.0-release"
// Push
git push
```
### Commit in master 
```
git checkout master
// Edit file readme.txt 
-------readme.txt---------
initial commit
Commit in master
--------------------------
// Commit
git commit -a -m "First commit after tag 1.0.0"
// Push
git push
```

### Hotfix 
```
git checkout 1.0.0-release
// Create branch hotfix-01
git branch hotfix-01
git checkout hotfix-01
git push -u origin hotfix-01
// Edit file readme.txt 
-------readme.txt---------
initial commit
First commit in 1.0.0-release
Hotfix-01
--------------------------
// Commit
git commit -a -m "hotfix-01"
// Push
git push

// Merge branch hotfix-01 to 1.0.0-release
git checkout 1.0.0-release
git merge hotfix-01
// Resolve conflicts
// Commit
git commit -a
// Push
git push

// Merge branch hotfix-01 to master
git checkout master
git merge hotfix-01
// Resolve conflicts ...
-------readme.txt---------
initial commit
Commit in master
Hotfix-01
--------------------------
// Commit
git commit -a
// Push
git push

// Remove hotfix branch
git branch -d hotfix-01
git push origin -d hotfix-01
```
### Git cherry-pick
Permet de reporter un commit d'une branche à une autre 
```
git checkout 1.0.0-release
// list of commits 
git log -p -2
git checkout master
git cherry-pick 08bef2a35de03548762a1cbc855a663895b2ec52
git push
```
[Back to Boc](./Boc)