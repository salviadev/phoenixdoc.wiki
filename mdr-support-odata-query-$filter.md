# Filtrer ($filter)
Faire une requête sur une entité avec un filtre nous permettra de récupérer des ressources à partir des critères précises. Un filtre est une combinaison d'une ou plusieurs opérateurs et/ou fonctions.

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

* lt (Inférieur)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=age lt 20
// Récupérer les utilisateurs qui ont moins de 20 ans
```

* le (Inférieur ou égal)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=age le 20
// Récupérer les utilisateurs qui ont moins ou égal à 20 ans
```

* gt (Supérieur)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=age gt 20
// Récupérer les utilisateurs qui ont plus que 20 ans
```

* ge (Supérieur ou égal)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=age ge 20
// Récupérer les utilisateurs qui ont 20 ans ou plus
```

* and (et)
```
GET {hostname}/data/mdr/{context}/odata/Users?$filter=age ge 20 and age le 30
// Récupérer les utilisateurs qui ont entre 20 ans et 30 ans
```

### Fonctions
***






[Back to Support odata options](./mdr-support-odata-options)