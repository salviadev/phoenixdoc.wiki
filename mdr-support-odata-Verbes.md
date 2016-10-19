# Verbes
On a les cinq types de requêtes possible (GET, POST, PUT, PATCH, DELETE) pour manipuler des ressources.
* [GET](./mdr-support-odata-verbes-get) : Récupérer une ou plusieurs ressources
* [POST](./mdr-support-odata-verbes-post) : Créer une ressource
* [PUT](./mdr-support-odata-verbes-put) : Modifier une ressource intégralement (toutes les propriétés)
* [PATCH](./mdr-support-odata-verbes-patch) : Modifier une ressource partiellement (une ou plusieurs propriétés)
* [DELETE](./mdr-support-odata-verbes-delete) : Supprimer une ressource

### 1. GET
***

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
GET {hostname}/data/mdr/{context}/odata/$metadata // Collection d'entités
GET {hostname}/data/mdr/{context}/odata/$metadata#Users // Meta-données de l'entité Users
```

### 2. POST
***
Création de ressource. 

**Exemples :**
* Créer un utilisateur  : 

```
POST {hostname}/data/mdr/{context}/odata/Users
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "nom": "DURANT",
    "prenom" : "Jean",
    "age" : 21,
    "gender" : "Male",
    "email" : "jean.durant@example.com"
}

```

Ajout d'un nouvelle utilisateur Jean Durant



### 3. PUT
***
Mettre à jour les propriétés d'une ressource par la méthode PUT. La mise à jour est faite intégralement.

**Exemples :**
* Mettre à jour les propriétés d'un utilisateur : 

```
PUT {hostname}/data/mdr/{context}/odata/Users(5)
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "nom": "DURANT",
    "prenom" : "Jean",
    "age" : 21,
    "gender" : "Male",
    "email" : "jean@gmail.com"
}

```

Mettre à jour l'e-mail de Jean (identifié par 5)

### 4. PATCH
***
Mettre à jour les propriétés d'une ressource par la méthode PATCH. La mise à jour est faite partiellement.

**Exemples :**
* Mettre à jour les propriétés d'un utilisateur : 

```
PATCH {hostname}/data/mdr/{context}/odata/Users(5)
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "email" : "jean@gmail.com"
}

```

Mettre à jour l'e-mail de Jean (identifié par 5)

### 5. DELETE
***
suppression d'une ou plusieurs ressources avec éventuellement des options.

**Exemples :**

* Supprimer un utilisateur identifié
```
DELETE {hostname}/data/mdr/{context}/odata/Users(5)
DELETE {hostname}/data/mdr/{context}/odata/Users(id=5)
```

* Supprimer plusieurs utilisateurs sans filtre
```
DELETE {hostname}/data/mdr/{context}/odata/Users
```
Suppression de tous les utilisateurs

* Supprimer plusieurs utilisateurs avec filtre ([$filter](./mdr-support-odata-query-$filter))
```
DELETE {hostname}/data/mdr/{context}/odata/Users?$filter=age lt 20
```
Suppression des tous les utilisateurs qui n'ont pas encore atteint 20 ans






[Back to Support odata](./mdr-support-odata)


