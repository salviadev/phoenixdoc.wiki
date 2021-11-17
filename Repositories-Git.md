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