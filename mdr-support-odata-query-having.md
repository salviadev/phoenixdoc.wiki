# Filtrer dans le cas d’agrégation (having)
l'option **having** permet de filtrer sur une requête avec agrégation.

```
GET {hostname}/data/mdr/{namespace}/odata/Users?groupby=age&aggregate=$sum(salaire) as totalSalaires&having=totalSaires ge 20000
```

Récupérer les groupes d'age qui ont les total de salaires de leurs membres supérieur ou égale 20000






[Back to Support odata options](./mdr-support-odata-options)