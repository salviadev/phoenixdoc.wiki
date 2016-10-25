# Extensions odata

## 1. Paramètre `$filter`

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


## 2. Paramètre `aggregate` (Agrégation)

l'option **aggregate** permet de faire des agrégations telles que $sum (faire la somme), $count (compter), $avg, $max, $min, $first ou $last

```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$sum(salaire) as totalSalaires 
// Récupérer le total de salaires de tous les utilisateurs
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?aggregate=$count() as nbUsers 
// obtenir le nombre d'utilisateurs
```


## 3. Paramètre `groupby` (Regroupement par propriétés)

l'option **groupby** permet de regrouper des ressources par propriétés.

Synthaxe : **groupby=propriete1,propriete2, propriete3, ...**

```
GET {hostname}/data/mdr/{namespace}/odata/Users?groupby=nom
// Grouper les utilisateurs par nom de famille
```

```
GET {hostname}/data/mdr/{namespace}/odata/Users?groupby=age,sex
// Récupérer tous les utilisateurs regroupés par age et par sexe
```


## 4. Paramètre `having` (Filtrer dans le cas d’agrégation)

l'option **having** permet de filtrer sur une requête avec agrégation.

```
GET {hostname}/data/mdr/{namespace}/odata/Users?groupby=age&aggregate=$sum(salaire) as totalSalaires&having=totalSaires ge 20000
```
Récupérer les groupes d'age qui ont les total de salaires de leurs membres supérieur ou égale 20000




***

[Back to MDR](./MDR)