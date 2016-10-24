# Visualisation de schémas et de données

Pour la manipulation de ressources, les méthodes du protocole http (GET, POST, PUT, PATCH, DELETE) rentre en jeux. On utilise un client qui supporte ces méthodes. Exemple, un simple navigateur (mozilla, internet explorer, chrome, ...) permet de faire une requête GET (visualisation).

*************
#### Visualisation de schémas

`http://localhost:7000/data/mdr/banque/odata/$entities`

Visualisation de toutes les entités du namespace banque

#### Import de données sur un MDR

`curl -v -F file=@compte-data.json -X POST "http://localhost:7000/data/mdr/banque/api/upload/Compte`


 









[Back to Utilisation](./mdr-utilisation)