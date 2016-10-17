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

* [$select](./mdr-support-odata-query-$select) : sélectionner les propriétés dont on a besoin d'une ressource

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
GET {hostname}/data/mdr/{context}/odata/Users(3)?$expand=adresses
```
Récupérer l'utilisateur identifié par 3 avec ses adresses

* [$top](./mdr-support-odata-query-$top) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$top=10
```
Récupérer au maximum 10 utilisateurs

* [$orderby](./mdr-support-odata-query-$orderby) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$orderby=nom

GET {hostname}/data/mdr/{context}/odata/Users?$orderby=nom asc
```
Trier par ordre croissant par nom

```
GET {hostname}/data/mdr/{context}/odata/Users?$orderby=nom desc, prenom desc
```
Trier par ordre décroissant par nom et par prénom

* [$skip](./mdr-support-odata-query-$skip) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$skip=12
```
Récupérer les utilisateurs à partir du 12ième

* [$search](./mdr-support-odata-query-$search) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$search=
```

* [$count](./mdr-support-odata-query-$count) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$count=true
```
fournir, avec le résultat de la requête, le nombre total des utilisateurs

* [$agregation](./mdr-support-odata-query-$agregation) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$agregation=12
```


* [$format](./mdr-support-odata-query-$format) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$format=json
```

* [$metadata](./mdr-support-odata-query-$metadata) : 

```
GET {hostname}/data/mdr/{context}/odata/Users?$metadata=12
```






[Back to MDR](./MDR)


