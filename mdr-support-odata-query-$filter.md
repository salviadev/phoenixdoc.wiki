# Filtrer ($filter)
Faire une requête sur une entité avec un filtre nous permettra de récupérer des ressources à partir des critères précises. Un filtre est une combinaison d'opérateurs et de fonctions.

### Opérateurs
***

* eq (égal)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=nom eq 'DURANT'
// Récupérer les utilisateurs dont le nom est DURANT
```
* ne (not égal)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=nom ne 'DURANT'
// Récupérer les utilisateurs dont le nom n'est pas DURANT
```





[Back to Support odata options](./mdr-support-odata-options)