# DELETE

suppression d'une ou plusieurs ressources avec éventuellement des options.

**Exemples :**

* Supprimer un utilisateur identifié
```
DELETE {hostname}/data/mdr/{namespace}/odata/Users(5)
DELETE {hostname}/data/mdr/{namespace}/odata/Users(id=5)
```

* Supprimer plusieurs utilisateurs sans filtre
```
DELETE {hostname}/data/mdr/{namespace}/odata/Users
```
Suppression de tous les utilisateurs

* Supprimer plusieurs utilisateurs avec filtre ([$filter](./mdr-support-odata-query-$filter))
```
DELETE {hostname}/data/mdr/{namespace}/odata/Users?$filter=age lt 20
```
Suppression des tous les utilisateurs qui n'ont pas encore atteint 20 ans








[Back to Support odata verbes](./mdr-support-odata-verbes)
