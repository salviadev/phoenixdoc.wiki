## Instalation 
### Installation `nodejs`

Télécharger et installer [Nodejs](https://nodejs.org/en/). 

### Installation `yarn`

`npm install --global yarn`

###  Install `gulp`

`npm install --global gulp-cli`

### Install `grunt`

`npm install --global grunt-cli`

### Installer [Git](https://gitforwindows.org/) et [TortoiseGit]( https://tortoisegit.org/download) (Normalement déjà fait)

### Installer [Visual Studio Code](https://code.visualstudio.com/download)

### Obtenir les projets
* Créer un répertoire `Accession`
* Cloner les projets dans le répertoire `Accession`

 `git clone https://salvia.visualstudio.com/DefaultCollection/SPO/_git/AccessionRV`

 `git clone https://salvia.visualstudio.com/DefaultCollection/SPO/_git/AccessionUX`

### Configurer l'accès au gestionnaire des paquets privé Salvia

Exécutez en tant qu'administrateur: 
`npm install -g vsts-npm-auth`

Dans le répertoire `Accession/AcessionRV` exécutez: 
`vsts-npm-auth -config .npmrc`

### Compiler AccessionRV 

Dans le répertoire `Accession/AcessionRV` exécutez: 

Générer les views:

`yarn view` 

Générer les entities:

`yarn entity` 

Installer les dépendances:

`yarn install` 

compiler:

`gulp` 




### Compiler AccessionUX 

Dans le répertoire `Accession/AcessionUX` exécutez: 

Installer les dépendances:

`yarn install` 

`grunt -install-client` 

Compiler:

`grunt` 

 

 [Back to Formation](./Formation)


## AccessionRV

`git clone https://salvia.visualstudio.com/DefaultCollection/SPO/_git/AccessionRV`


## AccessionUX

`git clone https://salvia.visualstudio.com/DefaultCollection/SPO/_git/AccessionUX`

##  `web.config` SPO

``` xml
<add key="SPO:AccessionBaseURI" value="http://localhost:3000" />
<add key="SPO:AccessionWebAppBase" value="http://localhost:9999/accession/index.html#!/" />
```
## `config.js` pour AccessionRV

``` javascript
// Fichier de configuration utilisateur dev de l'application
module.exports = {
    // Section valeurs par défaut pour les connexion aux sources de données
    defaultDataDriver: {
        SpoDirect: {
            dataProtocol: 'sql',
            options: {
                client: 'mssql',
                log: true,
                connection: {
                    server: 'localhost\\SQLEXPRESS',
                    database: 'SPOP_V17.2_PROMOTEUR',
                    user: 'sage',
                    password: 'sage',
                    options: {
                        encrypt: false,
                    }
                }
            }
        }
    },

    DocMerge: {
        url: 'http://localhost/DocMerge'
    },
    log: {
        stackTrace: false, // oui ou non pour le log de la pile d'exécution
        requestProperties: [ // propriétés à logger de la requête en plus de url et de la methode
            'body',
            'cookies',
            'headers'
        ],
        level: 'error' // niveau de log ('error' | 'info' | 'verbose' | 'debug' | 'silly' | 'none'), none=sans logs

    },
    version: {
        checkVersion: false, // oui ou non pour vérifier la compatibilité avec la version du mdr
        entityName: 'RVDossier' // entité utilisé pour obtenir la version du mdr
    },
    useGED: true, // oui ou non pour utiliser le MINI-GED intégré
    gedStoragePath: './documents', // storage path wheb integrated ged is used
    useCMIS: false, // oui ou non pour utiliser un GED
    useDocMerge: true, // oui ou non pour utiliser DocMerge
    simuSPO: true, // oui ou non pour utiliser le simulateur SPO
    resourcesFolder: './documents', // Repertoire ou se trouvent les images coresponde à "MGDIS:N03:Repertoire Fusions" de SPO
    useRights: false,  // Activation des droits
    userId: '00000005', // Default user Id
    profId: 'ADMCLI', // Default profile Id
    serverTiers: {
        host: null,
        tenant: null,
        authorization: null,
    },
    useInseeData: true,
    baseUrl: 'http://localhost/',
    spoUrl: 'http://localhost/GizehDev/',
    serverTimeout: undefined,
    pathAccessionUX: '../AccessionUX/public',
    pathChrome: 'C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe',
}

```