# Filtrer ($filter)
Faire une requête sur une entité avec un filtre nous permettra de récupérer des ressources à partir des critères précises. Un filtre est une combinaison d'une ou plusieurs opérateurs et/ou fonctions.

### Opérateurs
***

* eq (Equal)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=nom eq 'DURANT'
// Récupérer les utilisateurs dont le nom est DURANT
```

* ne (Not equal)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=nom ne 'DURANT'
// Récupérer les utilisateurs dont le nom n'est pas DURANT
```

* lt (Less than)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age lt 20
// Récupérer les utilisateurs qui ont moins de 20 ans
```

* le (Less than or equal to)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age le 20
// Récupérer les utilisateurs qui ont moins ou égal à 20 ans
```

* gt (Greater than)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age gt 20
// Récupérer les utilisateurs qui ont plus que 20 ans
```

* ge (Greater than or equal to)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age ge 20
// Récupérer les utilisateurs qui ont 20 ans ou plus
```

* and
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age ge 20 and age le 30
// Récupérer les utilisateurs qui ont entre 20 ans et 30 ans
```

* or
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=age eq 6 or age eq 12
// Récupérer les utilisateurs qui ont 6 ans ou 12 ans
```

* ()
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(age ge 6 and age le 12) or (age ge 26 and age le 32)
// Récupérer les utilisateurs qui ont entre 6 ou 12 ans ou entre 26 et 32 ans
```

* not
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=not (age ge 20 and age le 30)
// Récupérer les utilisateurs qui n'ont pas entre 20 et 30 ans
```

* add (Addition)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(age add 5) eq 20
// Récupérer les utilisateurs qui ont 15 ans
```

* sub (Subtraction)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(age sub 5) eq 10
// Récupérer les utilisateurs qui ont 15 ans
```

* mul (Multiplication)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(salaire mul 2) eq 3000
// Récupérer les utilisateurs qui ont un salaire multiplié 2 égal à 3000
```

* div (Division)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(salaire div 2) eq 1500
// Récupérer les utilisateurs qui gagne 3000 par mois
```

* mod (Modulo)
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=(salaire mod 3) eq 300
// Récupérer les utilisateurs dont le reste du salaire divisé par 3 égal à 300
```

### Fonctions
***

* startswith
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=startswith(nom, 'S')
// Récupérer les utilisateurs dont le nom commence par la lettre S
```

* endswith
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=endswith(nom,'T')
// Récupérer les utilisateurs dont le nom termine par la lettre T
```

* contains
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=contains(prenom,'fred')
// Récupérer les utilisateurs dont le prénom contient la chaine 'fred'
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=not contains(prenom,'fred')
// Récupérer les utilisateurs dont le prénom ne contient pas la chaine 'fred'
```
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=contains(prenom,'%es%te')
// Wildcard comme l'opérateur LIKE du SQL
```

* length
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=length(nom) le 20
// Récupérer les utilisateurs dont le nom ne dépasse pas 20 caractères
```

* indexof
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=indexof(prenom,'fred') eq 0
// Récupérer les utilisateurs dont le prénom commence par la chaine fred
```

* substring
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=substring(nom,0,3) eq 'fred'
// Récupérer les utilisateurs dont le prénom commence par la chaine fred
```

* tolower
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=tolower(prenom) eq 'jean'
// Récupérer les utilisateurs dont le prénom est égal à la chaine jean (ignore la casse)
```

* toupper
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=toupper(nom) eq 'DURANT'"
// Récupérer les utilisateurs dont le nom est égal à la chaine jean (ignore la casse)
```

* trim
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=trim(nom) eq nom
// Récupérer les utilisateurs dont le nom ne commence et ne se termine pas par du blanc
```
### Filter sur une propriété de sous-entité
*****
```javascript
GET {hostname}/data/mdr/{namespace}/odata/SpoResa?$expand=lots&$filter=(lots/idLot in (23,24))
```
Quand une propriété est une relation ou une propriété de type array, [$expand](./mdr-support-odata-query-$expand) n'est pas nécessaire. Donc, on a pas à mettre **$expand=lots**
```javascript
GET {hostname}/data/mdr/{namespace}/odata/SpoResa?$filter=(lots/idLot in (23,24))
```

### Exemples complexes
********************************** * *******************************************************
```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=startswith(tolower(prenom), 'i') and (age ge 20 and age le 30) and (salaire ge 3000) and (toupper(nom) eq 'DURANT' or toupper(nom) eq 'SALE') 
```
Récupérer les utilisateurs dont le prénom commence par le caractère i, le nom est soit DURANT ou soit SALE, l'age entre 20 et 30 ans et qui touchent au moins 3000 euros.

****************************************** * ***********************************************

* [Voir des extensions du $filter](./mdr-extensions-odata)


[Back to Support odata options](./mdr-support-odata-options)