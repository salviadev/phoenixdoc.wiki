# Tri ($orderby)
l'option **$orderby** nous permet de faire des tri (ascendant ou descendant) sur une ou plusieurs propriétés.

Synthaxe : **$orderby=propriete [asc ou desc],propriete [asc ou desc],...**

Parti peut se présenter dans trois cas : 
* **propriete**      : tri ascendant
* **propriete asc**  : tri ascendant
* **propriete desc** : tri descendant

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom  
// Tri croissant
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom desc 
// Tri décroissant
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom,age 
// Tri croissant sur deux propriétés
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$orderby=nom asc,age desc 
// Tri croissant sur le nom et décroissant sur l'age
```




[Back to Support odata options](./mdr-support-odata-options)