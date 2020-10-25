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
----------------
git add readme.txt
git commit -a -m "Initialization"
git push

git tag 1.0.0
git push origin 1.0.0
```