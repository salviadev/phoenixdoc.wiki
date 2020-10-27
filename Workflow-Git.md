## Workflows Git
* [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
* [GitHub Flow](https://guides.github.com/introduction/flow/)

## Accession Flow

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/git/Workflow%20Accession.svg)

### Commit in master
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
```

### Create branch `1.0.0-release`
```
git checkout master
// Create branch from master
git branch 1.0.0-release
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

### Feature 
```
git checkout master
// Create branch psla
git branch psla
git checkout psla
git push -u origin psla
// Edit file readme.txt 
-------readme.txt---------
initial commit
Commit in master
First commit in psla
--------------------------
// Commit
git commit -a -m "psla"
// Push
git push

// Merge branch psla to master
git checkout master
git merge psla
// Resolve conflicts
// Commit
git commit -a
// Push
git push

// Remove psla branch
git branch -d psla
git push origin -d psla
```
### Hotfix
`cherry-pick` permet de reporter un ou plusieurs commits d'une branche à une autre 
```
git checkout 1.0.0-release
// list of commits 
git log -p -2
git checkout master
git cherry-pick 08bef2a35de03548762a1cbc855a663895b2ec52
git push
```
[Back to Boc](./Boc)