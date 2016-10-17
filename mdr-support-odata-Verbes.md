# Verbes
On a les quatre types de requêtes possible (GET, POST, PUT, DELETE) pour manipuler des ressources.

### GET
Récupération d'une ou plusieurs ressources avec éventuellement des options. 

**Exemples :**
* Tous les utilisateurs
```
GET {hostname}/data/mdr/{context}/odata/Users
```
* Un utilisateur par son identifiant
```
GET {hostname}/data/mdr/{context}/odata/Users(1)
GET {hostname}/data/mdr/{context}/odata/Users(id=1)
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
**_.../entity?$count=true :_** ne tient pas compte d'un quelconque filtre
```
GET {hostname}/data/mdr/{context}/odata/Users?$count=true
```
fournir, avec le résultat de la requête, le nombre total des utilisateurs

**_.../entity/$count :_** tient compte de filtre
```
GET {hostname}/data/mdr/{context}/odata/Users/$count?$filter=age ge 20
```
récupérer seulement le nombre total des utilisateurs qui ont au moins 20

```
GET {hostname}/data/mdr/{context}/odata/Users?$count=true
```
fournir, avec le résultat de la requête, le nombre total des utilisateurs

* [aggregate](./mdr-support-odata-query-aggregate) : $sum, $count

```
GET {hostname}/data/mdr/{context}/odata/Users?aggregate=$sum(salaire) as totalSalaires
```
Récupérer le total de salaires de tous les utilisateurs

* [groupby](./mdr-support-odata-query-groupby) :

```
GET {hostname}/data/mdr/{context}/odata/Users?groupby=age
```
Grouper les utilisateurs par age

* [having](./mdr-support-odata-query-having) :

```
GET {hostname}/data/mdr/{context}/odata/Users?groupby=age&aggregate=$sum(salaire) as totalSalaires&having=totalSaires ge 20000
```
Récupérer les groupes d'age qui ont les total de salaires de leurs membres supérieur ou égale 20000

* [$metadata](./mdr-support-odata-query-$metadata) : 

```
GET {hostname}/data/mdr/{context}/odata/Users(1)/$metadata
```
Récupérer le méta-données de l'utilisateur identifié par 1







[Back to MDR](./MDR)


