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

Exemple 2 : Filtrer le résultat d'un `leftJoin`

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

## 6. Paramètre `innerJoin` (Correspond au jointure Inner Join)

INNER JOIN, aussi appelée EQUIJOIN, est un type de jointure entre deux tables. Il permet de retourner les enregistrements lorsqu’il y a au moins une ligne dans chaque colonne qui correspond à la condition.

Son fonctionnement est identique à celui de `leftJoin`.

## 7. Function `NextId()`
Offre la possibilité de générer une clé (integer) auto incrémenté. Par exemple, sur un POST si l'entité n'a pas de clé (id non renseigné) le MDR lui attribuera automatiquement un numéro unique croissant. Mais si sur le POST l'entité a une clé renseigné elle doit être unique sinon la requête sera rejeté. Donc, le client pourra obtenir le ou les prochains id : 

```javascript
GET .../odata/entity/NextId() // Obtenir le prochain id
GET .../odata/entity/NextId(range=3) // Obtenir le trois prochains ids
```

Exemple de réponse : 
```javascript
{
  first : 22,
  last : 22
}
```


***

[Back to MDR](./MDR)