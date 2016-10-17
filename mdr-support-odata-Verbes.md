# Verbes
On a les quatre types de requêtes possible (GET, POST, PUT, DELETE) pour manipuler des ressources.

### GET
Récupération d'une ou plusieurs ressources avec éventuellement des options. 

**Exemples :**
* Plusieurs utilisateurs
```
GET {hostname}/data/mdr/{context}/odata/Users
```
* Un utilisateur
```
GET {hostname}/data/mdr/{context}/odata/Users(1)
```

##Options : 

la possibilité de ne sélectionner que quelques propriétés ([$select](./mdr-support-odata-query-$select) et d'obtenir un résultat à partir d'un filtre  ([$filter](./mdr-support-odata-query-$filter).


