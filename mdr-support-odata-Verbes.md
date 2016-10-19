# Verbes
On a les cinq types de requêtes possible (GET, POST, PUT, PATCH, DELETE) pour manipuler des ressources.
* [GET](./mdr-support-odata-verbes-get) : Récupérer une ou plusieurs ressources
* [POST](./mdr-support-odata-verbes-post) : Créer une ressource
* [PUT](./mdr-support-odata-verbes-put) : Modifier une ressource intégralement (toutes les propriétés)
* [PATCH](./mdr-support-odata-verbes-patch) : Modifier une ressource partiellement (une ou plusieurs propriétés)
* [DELETE](./mdr-support-odata-verbes-delete) : Supprimer une ressource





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


