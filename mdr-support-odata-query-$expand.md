# Entités ($expand)
l'option **$expand** permet de regrouper des ressources par propriétés.

GET {hostname}/data/mdr/{context}/odata/Users(3)?$expand=adresses

Récupérer l'utilisateur identifié par 3 avec ses adresses

Synthaxe : **groupby=propriete1,propriete2, propriete3, ...**

```
GET {hostname}/data/mdr/{context}/odata/Users?groupby=age,sex
```

Récupérer tous les utilisateurs regroupés par age et par sexe




[Back to Support odata options](./mdr-support-odata-options)