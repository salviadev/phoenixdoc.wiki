# sélection ($select)
Faire une requête sur une entité avec une sélection de propriétés dont on a besoin. Dans le résultat de la requête on aura seulement les propriétés sélectionnées.

Synthaxe : **$select=propriete1,propriete2,propriete3**

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$select=nom,prenom
```

Quand une propriété est une relation ou une propriété de type array, [$expand](./mdr-support-odata-query-$expand) n'est pas nécessaire.

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$select=id,prenom,nom,comptes/solde
```





[Back to Support odata options](./mdr-support-odata-options)