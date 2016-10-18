* [having](./mdr-support-odata-query-having) :

```
GET {hostname}/data/mdr/{context}/odata/Users?groupby=age&aggregate=$sum(salaire) as totalSalaires&having=totalSaires ge 20000
```
Récupérer les groupes d'age qui ont les total de salaires de leurs membres supérieur ou égale 20000