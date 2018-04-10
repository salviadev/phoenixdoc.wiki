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