# Verbes
On a les quatre types de requêtes possible (GET, POST, PUT, DELETE) pour manipuler des ressources.

### GET
Récupération d'une ou plusieurs ressources avec éventuellement des options. 

**Exemples :**
* Plusieurs utilisateurs
```
GET {hostname}/data/mdr/{context}/odata/Users
```
* Un utilisateur par son identifiant
```
GET {hostname}/data/mdr/{context}/odata/Users(1)
```

**Options :**

* [$select](./mdr-support-odata-query-$select) : sélectionner les propriétés dont on a besoin

```
GET {hostname}/data/mdr/{context}/odata/Users?$select=nom,prenom
```
Récupérer le nom et prénom des utilisateurs
* [$filter](./mdr-support-odata-query-$filter) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$select=nom,prenom&$filter=age ge 18
```
Récupérer le nom et prénom des utilisateurs qui ont au moins 18 ans

* [$expand](./mdr-support-odata-query-$expand) : 

```
GET {hostname}/data/mdr/{context}/odata/Users(3)?$expand=childrens
```
Récupérer l'utilisateur qui a l'identifiant 3 avec ses enfants : {id: 3, prenom: "Jean" }


[Back to MDR](./MDR)


