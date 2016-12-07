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
  "routes": [],
  "logService": {}

}

```
**PhenixBusServer/rules.json**







*******
[Back to BUS](./BUS)