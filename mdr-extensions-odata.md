# Extensions odata

## Paramètre `$filter`
***
Ajout des nouvels opérateurs

 - Opérateur `in`
```
$filter=browser in ('chrome', 'ie', 'firefox')
$filter=type in (12, 20, 18)
```

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=nom in ('DURANT','KAMARA')
// Récupérer les utilisateurs dont le nom est soit DURANT ou soit KAMARA
```


## Paramètre aggregate (Agrégation)
***

l'option **aggregate** permet de faire des agrégations telles que $sum (faire la somme), $count (compter), $avg, $max, $min, $first ou $last

```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$sum(salaire) as totalSalaires 
// obtenir le total de salaires
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$count() as nbUsers 
// obtenir le nombre d'utilisateurs
```

## Paramètre groupby (Regroupement par propriétés)
***
l'option **groupby** permet de regrouper des ressources par propriétés.

Synthaxe : **groupby=propriete1,propriete2, propriete3, ...**

```
GET {hostname}/data/mdr/{namespace}/odata/Users?groupby=age,sex
```

Récupérer tous les utilisateurs regroupés par age et par sexe

***
* [having](./mdr-support-odata-query-having)

[Back to MDR](./MDR)