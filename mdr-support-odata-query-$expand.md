# Relation entre entités ($expand)
Par défaut, une propriété référençant une ou plusieurs ressources d'une autre entité n'est pas fournie dans le résultat d'une requête, l'option **$expand** permet de le fournir. Par exemple, grâce à cette option, on peut fournir dans la même requête une ressource avec d'autres ressources issues d'entité différente avec qui elle est liées. On peut également avoir des **$expand** imbriqués.

Synthaxe : **$expand=propriete1[([[$select](./mdr-support-odata-query-$select)][,[$filter](./mdr-support-odata-query-$filter)])],propriete2[([[$select](./mdr-support-odata-query-$select)][[,[$filter](./mdr-support-odata-query-$filter)],[,[$expand](./mdr-support-odata-query-$expand)]])],...**

Exemple :
Client (1,1)----------------(1..*) Compte

```
GET {hostname}/data/mdr/{namespace}/odata/Client(3)?$expand=comptes 
// Récupérer le client 3 avec ses comptes
```
```
GET {hostname}/data/mdr/{namespace}/odata/Client(3)?$expand=comptes($select=numero) 
// Récupérer le client 3 avec ses numéros de compte
```
```
GET {hostname}/data/mdr/{namespace}/odata/Client(3)?$expand=comptes($select=numero,$filter=solde ge 100000) 
// Récupérer le client 3 avec ses numéros des comptes qui ont un solde supérieur ou égal 10000
```
```
GET {hostname}/data/mdr/{namespace}/odata/Client(3)?$expand=comptes,adresses 
// Récupérer le client 3 avec ses comptes et ses adresses
```
```
GET {hostname}/data/mdr/{namespace}/odata/Client(3)?$expand=comptes($expand=operations) 
// Récupérer le client 3 avec ses comptes et les opérations de chaque compte
```

**Cas particulier d'un `$expand` (`$levels`)** : 

Une table avec la relation sur lui même : parent avec la relation enfants. Le `$levels` nous permet de préciser à combien de niveau on souhaite s'arrêter de faire la jointure : on peut mettre une valeur numérique ou "max"





[Back to Support odata options](./mdr-support-odata-options)