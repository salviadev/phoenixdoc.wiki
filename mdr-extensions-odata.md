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

## 5. Paramètre `leftJoin` (Correspond au jointure Left Join)
LEFT JOIN est un type de jointure entre 2 tables. Cela permet de lister tous les résultats de la table de gauche (left = gauche) même s’il n’y a pas de correspondance dans la deuxième table. La valeur NULL est mise dans les lignes aux niveaux des colonnes de la deuxième table s'il n'y a pas de correspondance.

Dans notre cas, la jointure `leftJoin` est utilisé sur une entité avec soit une ou plusieurs propriété(s) complexe(s), soit une ou plusieurs relation(s) ou soit un mélange de deux. Que la jointure se fasse sur une propriété ou une relation, les colonnes produits de la propriété ou de la relation sont préfixé par le nom de ce dernier : `propriété_colonne` ou `relation_colonne`.

Pour les exemples suivants on se base sur les entités définies [ici](./mdr-utilisation-schema-create) et on montrera l'entêtes de colonnes du résultat des requêtes.

Exemple 1 : `leftJoin` sur l'entité `User` avec ses deux relations `comptes` et `adresses`

```javascript 

GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin=comptes,adresses

/*
|matricule|nom|prenom|age|salaire|gender|comptes_numero|comptes_solde|comptes_libelle|adresses_rue|adresses_codePostal|adresses_ville|adresses_pays|
*/
```

Exemple 2 : `leftJoin` sur une chaîne de relations

```javascript 
GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin={relation1}/{relation2}/...

GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin=comptes/operations
// |matricule|nom|prenom|age|salaire|gender|comptes_numero|comptes_solde|comptes_libelle|operations_id|operations_libelle
```

Exemple 3 : Filtrer le résultat d'un `leftJoin`

```javascript 
// Filtre en paramètre de la propriété ou de la relation d'un `leftJoin`
GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin=comptes($filter=salaire ge 30000)
```

```javascript 
// Par $filter
GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin=comptes&$filter=comptes_salaire ge 30000
```

On a le même résultat dans les deux cas de filtre.

**Cas particulier d'un `leftJoin` (`$levels`)** : 

Une table avec la relation sur lui même : parent avec la relation enfants. Le `$levels` nous permet de préciser à combien de niveau on souhaite s'arrêter de faire la jointure : on peut mettre une valeur numérique ou "max"

Person ----------[children](0..*)-> Person

```javascript 

GET {hostname}/data/mdr/{namespace}/odata/Person?leftJoin=children($levels=2)

/*
|id|nom|prenom|children_id|children_nom|children_prenom|children_2_id|children_2_nom|children_2_prenom|
*/
```

$levels=2 => Une personne, ses enfants, les enfants de ses enfants

**Remarque :** 

les doublures dans les jointures sont gérés en ajoutant des alias (leftJoin=rel1,rel2/rel1 => alias rel1_id, rel2_id, rel1_2_id)

## 6. Paramètre `innerJoin` (Correspond au jointure Inner Join)

INNER JOIN, aussi appelée EQUIJOIN, est un type de jointure entre deux tables. Il permet de retourner les enregistrements lorsqu’il y a au moins une ligne dans chaque colonne qui correspond à la condition.

Son fonctionnement est identique à celui de `leftJoin`.

## 7. Paramètre `$select`

Support des alias dans les selections ($select=id as idDossier, lots/id as idLot) et les jointures (leftJoin=lots as lots2, lots/lotImmo as immo)

```javascript 

GET {hostname}/data/mdr/{namespace}/odata/User?leftJoin=comptes as mes_comptes,comptes/operations as mes_operations&$select=nom as name,mes_comptes_numero as numeroCompte,mes_operations_libelle as libelleOperation,comptes/operations/libelle as lib&$filter=mes_comptes_numero eq 100000

/*
|name|numeroCompe|libelleOperation|comptes|
*/
```

## 8. Paramètre `$format`

Support de la récupération de données sous différents formats (json, csv), compressé ou pas (gzip) : par défaut format json

```javascript 
GET {hostname}/data/mdr/{namespace}/odata/User?$format=json // json non compressé
GET {hostname}/data/mdr/{namespace}/odata/User?$format=gzip // json compressé
GET {hostname}/data/mdr/{namespace}/odata/User?$format=json;gzip // json compressé
GET {hostname}/data/mdr/{namespace}/odata/User?$format=csv // csv non compressé
GET {hostname}/data/mdr/{namespace}/odata/User?$format=csv;gzip // csv compressé
```

***

[Back to MDR](./MDR)