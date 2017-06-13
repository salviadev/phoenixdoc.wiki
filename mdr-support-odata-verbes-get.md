# GET

Récupération d'une ou plusieurs ressources avec éventuellement des options. 

**Exemples :**
* Tous les utilisateurs
```
GET {hostname}/data/mdr/{namespace}/odata/Users
```
* Un utilisateur par son identifiant
```
GET {hostname}/data/mdr/{namespace}/odata/Users(1)
GET {hostname}/data/mdr/{namespace}/odata/Users(id=1)
GET {hostname}/data/mdr/{namespace}/odata/Users(id=1,pro2=xxxx)
```

**Options :**

* [$select](./mdr-support-odata-query-$select) : sélectionner les propriétés dont on a besoin d'une ressource

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$select=nom,prenom
```
Récupérer le nom et prénom des utilisateurs
* [$filter](./mdr-support-odata-query-$filter) : 

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$select=nom,prenom&$filter=age ge 18
```
Récupérer le nom et prénom des utilisateurs qui ont au moins 18 ans

* [$expand](./mdr-support-odata-query-$expand) : 

```
GET {hostname}/data/mdr/{namespace}/odata/Users(3)?$expand=adresses
```
Récupérer l'utilisateur identifié par 3 avec ses adresses

* [$top](./mdr-support-odata-query-$top) : 

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$top=10
```
Récupérer au maximum 10 utilisateurs

* [$orderby](./mdr-support-odata-query-$orderby) : 

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom

GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom asc
```
Trier par ordre croissant par nom

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom desc, prenom desc
```
Trier par ordre décroissant par nom et par prénom

* [$skip](./mdr-support-odata-query-$skip) : 

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$skip=12
```
Récupérer les utilisateurs à partir du 12ième

* [$count](./mdr-support-odata-query-$count) :

**_.../entity?$count=true :_** ne tient pas compte d'un quelconque filtre
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$count=true
```
fournir, avec le résultat de la requête, le nombre total des utilisateurs

**_.../entity/$count :_** tient compte de filtre
```
GET {hostname}/data/mdr/{namespace}/odata/Users/$count?$filter=age ge 20
```
récupérer seulement le nombre total des utilisateurs qui ont au moins 20


* [$metadata](./mdr-support-odata-query-$metadata) : 

```
GET {hostname}/data/mdr/{namespace}/odata/$metadata // Collection d'entités
GET {hostname}/data/mdr/{namespace}/odata/$metadata#Users // Meta-données de l'entité Users
```

* [Voir extensions odata ...] (./mdr-extensions-odata)


[Back to Support odata verbes](./mdr-support-odata-verbes)