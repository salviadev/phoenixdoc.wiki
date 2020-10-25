## Workflows Git

## Workflow Git Accession

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/git/Workflow%20Accession.svg)

[Back to Boc](./Boc)

### Create tag 1.0.0
```
git switch master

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
git switch master
// Create branch from tag 1.0.0
git branch 1.0.0-release 1.0.0
// Switch to branch
git switch 1.0.0-release
// Push branch
git push -u origin 1.0.0-release
```

### Commit in branch `1.0.0-release`
```
git switch 1.0.0-release
// Create branch from tag 1.0.0
git branch 1.0.0-release 1.0.0
// Switch to branch
git switch master 1.0.0-release
// Push branch
git push -u origin 1.0.0-release
```
