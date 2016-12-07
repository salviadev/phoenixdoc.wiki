# Installation et paramétrage
Dans la mise en place du bus, on fait une installation et un paramétrage (routes et service log)

## Installation du Bus
Pour installer le Bus, il faut récupérer d'abord ses sources

```json
git clone https://salvia.visualstudio.com/DefaultCollection/PhenixAdmin/_git/PhenixBusServer
// En ligne de commandes
```

Ensuite, il faut se positionner dans le répertoire de sources récupérés et installer les dépendances

```json
cd PhenixBusServer
npm install
// En ligne de commandes
```


## Paramétrage
Le paramétrage consiste à définir des routes et à configurer le service de logs. Il y a un seul fichier de configuration nommé `rules.json` (un fichier json). Le fichier se trouve à la racine du bus.

```json
{
  "routes": [], // une liste de routes (une route = objet)
  "logService": {} // service du log
}
```
**PhenixBusServer/rules.json**

* Une route : c'est un objet qui peut avoir les propriétés ci-dessous. Toutes ou quelques unes.

```json

{
  "name": "nom_du_route",
  "routePattern": "*/sms/*", // route prise si l'uri d'une requête au bus contient sms
  "regex": "^\/", // premier / rencontré dans remplacé par la valeur de la propriété replace /data/mdr/
  "replace": "/data/mdr/", // remplace / par
  "hostname": "http://phenix.salviadeveloppement.com",
  "needAuth": false,
  "uriModuleAdmin": "/data/PhenixAdmin/odata/Authentif"
}

```





*******
[Back to BUS](./BUS)