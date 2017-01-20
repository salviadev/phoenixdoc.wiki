# Introduction
Service route est un module nodejs qui permet de faciliter le développement de services web : 
* il permet la définition de routes par configuration,
* il permet la génération de la documentation swagger,
* il offre une interface graphique de test intégré.

Ce Wiki est un document permettant de montrer comment l'utiliser.

# Intégration du module dans un projet services web

## Installation du module
Dans le fichier (`package.json`) de dépendances de module, il faut ajouter le module service route :

```javascript

{
 …
 "dependencies": {
    …
    "ServiceRoute": "git+https://salvia.visualstudio.com/DefaultCollection/PhenixAdmin/_git/ServiceRoute#master",
    …
 },
 ...
}

```

Puis l'installer avec la commande `npm install`

* [Logs](./ServiceRoute-logs)

[Back to Home](./)