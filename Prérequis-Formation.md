### Installation `nodejs`

Télécharger et installer [Node14](https://nodejs.org/en/). 

### Installation `yarn`

`npm install --global yarn`

###  Install `gulp`

`npm install --global gulp-cli`

### Install `grunt`

`npm install --global grunt-cli`

### Installer [Git](https://tortoisegit.org/download/) et [TortoiseGit]( https://tortoisegit.org/download) (Normalement déjà fait)

### Installer [Visual Studio Code](https://code.visualstudio.com/download)

### Obtenir les projets de formation
* Créer un répertoire `formation`
* Cloner les projets dans le répertoire `formation`

 `git clone https://github.com/salviadev/AccessionRV`

 `git clone https://github.com/salviadev/AccessionUX`

### Configurer l'accès au gestionnaire des paquets privé Salvia

Exécutez en tant qu'administrateur: 
`npm install -g vsts-npm-auth`

Dans le répertoire `formation/AcessionRV` exécutez: 
`vsts-npm-auth -config .npmrc`

### Compiler AccessionRV 

Dans le répertoire `formation/AcessionRV` exécutez: 

Générer les views:

`yarn view` 

Générer les entities:

`yarn entity` 

Installer les dépendances:

`yarn install` 

compiler:

`gulp` 




### Compiler AccessionUX 

Dans le répertoire `formation/AcessionUX` exécutez: 

Installer les dépendances:

`yarn install` 

`grunt -install-client` 

Compiler:

`grunt` 

 

 [Back to Formation](./Formation)