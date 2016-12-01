# Nombre total de ressources ($count)
l'option **$count** permet de connaitre le nombre total de ressources d'une entité. Deux manières de faire :

* Fournir, avec le résultat de la requête, le nombre total de ressources en tenant compte du filtre (**.../entity?$count=true**)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age ge 20&$count=true
```
fournir, avec le résultat de la requête, le nombre total des utilisateurs qui ont au moins 20

* Fournir seulement le nombre total de ressources en tenant compte du filtre
(**.../entity/$count**)

```
GET {hostname}/data/mdr/{namespace}/odata/Users/$count?$filter=age ge 20
````
récupérer seulement le nombre total des utilisateurs qui ont au moins 20





[Back to Support odata options](./mdr-support-odata-options)