## 1. Numéros automatiques : fonction `NextId()`
Offre la possibilité de générer une ou plusieurs clé(s) (integer) auto incrémenté(s). Par exemple, sur un POST si l'entité n'a pas de clé (id non renseigné) le MDR lui attribuera automatiquement un numéro unique croissant. Mais si sur le POST l'entité a une clé renseigné, elle doit être unique sinon la requête sera rejeté. 

Donc avec cette fonction, le client pourra obtenir le ou les prochains id : 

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

## 2. Auto-expand
Auto-expand par le header de la requête (Get, Post, Put ou Patch). Obtenir un ou plusieurs objets avec toutes les propriétés complexes auto-expanded en précisant dans le header de la requête la préférence `Prefer : return-content; auto-expand` :

```javascript
GET .../odata/entity
Prefer: return-content; auto-expand

GET .../odata/entity(1)
Prefer: return-content; auto-expand
```

La récursivité est supportée

## 3. If-Match (Concurrency check)
Le MDR supporte le contrôle d'accès concurrent à l'aide du mécanisme ETag et du header If-Match.

Dans le cas de PUT, PATCH, DELETE sur une entité
Si le header de la requête contient :
```javascript
If-Match : "xxx"
```

Une requête conditionnelle est exécutée du genre : 
```javascript
UPDATE ... SET ... WHERE _dtm = 'xxx' AND id = ....
```

* Si le résultat de la requête SQL renvoie 0 cela signifie que l'entité a changé à l'insu de l'appelant et donc qu'il y a un conflit d'accès concurrent. Dans ce dernier cas, on renvoie l'erreur 412 (Precondition failed).
* En cas de succès, on renvoye dans le header de la réponse le nouvel ETag
```javascript
ETag : "xxx"
```

**Remarque** : 
* cela ne concerne pas le DELETE en masse, ni le json-patch en mode batch

**Utils** :
* [If-Match](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-Match)
* [Etag](https://en.wikipedia.org/wiki/HTTP_ETag)

## 4. Download de données
Il permet de télécharger les données d'un tenant dans une base. Les données sont téléchargées dans un zip qui contient : 
* un script pour uploader les données,
* un fichier pour chaque entité contenant les données du tenant.

```javascript
.../{namespace}/api/download?tenantId=1&format=odata&expandEntity=true
```
* format (optionnel) : données récupérées sous format odata,
* expandEntity (optionnel) : active l'auto-expand sur les entités


***

[Back to MDR](./MDR)