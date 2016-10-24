# Agrégation (aggregate)
l'option **aggregate** permet de faire des agrégations telles que $sum (faire la somme), $count (compter), $avg, $max, $min, $first ou $last

```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$sum(salaire) as totalSalaires 
// obtenir le total de salaires
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$count() as nbUsers 
// obtenir le nombre d'utilisateurs
```



[Back to Support odata options](./mdr-support-odata-options)