# Support JSON Patch et historisation
Support de json patch et historisation

## 1. JSON Patch
* [Standard IETF RFC6902](https://tools.ietf.org/html/rfc6902),
* format JSON qui décrit une séquence d'opérations à appliquer à un document JSON ou une structure de données serialisable en JSON,
* la séquence est transactionnelle,
* s'utilise typiquement avec HTTP PATCH,
* type mime : "application/json-patch+json".

Remarques : 
* pour le MDR le PATCH json-patch peut et doit coexister avec le PATCH classique odata. On pourra les distinguer par le type mime dans le header "Content-Type" 
* la réponse pourra être 204 No Content ou l'objet complet ou ... un JSON patch ! Pour négocier la préférence du client ou pourrait s'appuyer sur le header "Accept" et/ou "Prefer: return=minimal"

## 2. Structure JSON Patch
* op : test, add, remove, replace, move, copy
* path : la propriété concernée
* value : la nouvelle valeur
* from : propriété source pour copy et move
* cas des propriété de type array on indique l'index dans le path ; le symbole "-" permet d'indiquer la fin du array pour le add

```javascript
   [
     { "op": "test", "path": "/a/b/c", "value": "foo" },
     { "op": "remove", "path": "/a/b/c" },
     { "op": "add", "path": "/a/b/c", "value": [ "foo", "bar" ] },
     { "op": "replace", "path": "/a/b/c", "value": 42 },
     { "op": "move", "from": "/a/b/c", "path": "/a/b/d" },
     { "op": "copy", "from": "/a/b/d", "path": "/a/b/e" }
   ]
```

Remarques :
* pour le MDR : dans le cas SQL on utilisera le id de l'item au lieu de l'index du array
* pour le MDR : move et copy ont peu d'utilité, add et remove a priori uniquement pour les collections

Exemple de requête http : 
```javascript
PATCH {hostname}/data/mdr/odata/User(1) HTTP/1.1
Content-Type: application/json-patch+json

[
     { "op": "add", "path": "/email", "value": "jean.paul@gmail.com" }
]
```
## 3. Extensions pour l'historisation
On pourrait utiliser le JSON patch comme format d'historisation.
Il serait souhaitable de rajouter la propriété "oldValue" pour rendre réversible les modifications. Il faudrait également traduire le remove par un archivage plutôt qu'une suppression.


*******

[Back to MDR](./MDR)

