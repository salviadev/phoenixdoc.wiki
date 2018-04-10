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

## 4. refer-metadata

* Problème :
Dans chaque requête GET, le propriété `@odata.context` est retourné dans l'objet avec le nom du MDR, cela pose de problème de sécurité sur le MDR.
```javascript
{
    "@odata.context": "http://localhost:7000/data/mdr/banque/odata/$metadata#Compte",
    ...
}
```
* Solution : Avec le header `refer-metadata`, on peut masquer le nom du MDR par l'intermédiaire d'un médiateur :
       - un client fait la requête au médiateur,
       - le médiateur redirige la requête en ajoutant l'entête `refer-metadata` avec son propre nom (path)
       - le MDR va mettre dans "@odata.context" le nom contenu dans le `refer-metadata` au lieu de son propre nom

Exemples :
   Avec `refer-metadata = "http://localhost:6000/mediateur/banque/odata/Compte"`

`Au lieu de`
```javascript
{
    "@odata.context": "http://localhost:7000/data/mdr/banque/odata/$metadata#Compte",
    ...
}
```
`On a`
```javascript
{
    "@odata.context": "http://localhost:6000/mediateur/banque/odata/$metadata#Compte",
    ...
}
```

## 5. Download de données
Support du téléchargement du contenu d'une source de données sous format json dans un ZIP. Le zip contient : 
* un script pour uploader les données,
* un fichier pour chaque entité contenant les données

```javascript
.../{namespace}/api/download?expandEntity=true
```

* expandEntity (optionnel) : active l'auto-expand sur les entités


***

[Back to MDR](./MDR)