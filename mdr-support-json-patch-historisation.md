# Support JSON Patch, historisation et traitement batch
Support de json patch et historisation

## 1. JSON Patch
* [Standard IETF RFC6902](https://tools.ietf.org/html/rfc6902),
* format JSON qui décrit une séquence d'opérations à appliquer à un document JSON ou une structure de données serialisable en JSON,
* la séquence est transactionnelle,
* s'utilise typiquement avec HTTP PATCH,
* type mime : "application/json-patch+json".

Remarques : 
* pour le MDR le PATCH json-patch coexiste avec le PATCH classique odata. On les distinguent par le type mime dans le header "Content-Type"
* la réponse pourra être 204 No Content ou l'objet complet ou un JSON patch. Pour négocier la préférence du client on pourrait s'appuyer sur le header "Prefer" :
* "Prefer: return=minimal" => 204 No Content
* "Prefer: return=representation" => objet complet
* "Prefer: return=json-patch" => delta json-patch

### a. Structure JSON Patch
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
* pour le MDR : dans le cas SQL on utilise le id de l'item au lieu de l'index du array
* pour le MDR : move et copy ont peu d'utilité, add a priori uniquement pour les collections
* pour le MDR : remove pour les collections et pour une propriété simple servant à supprimer sa valeur

Exemple de requête http : 
```javascript
PATCH {hostname}/data/mdr/{namespace}/odata/User(1) HTTP/1.1
Content-Type: application/json-patch+json

[
     { "op": "add", "path": "/email", "value": "jean.paul@gmail.com" }
]
```

### b. Exemples de réponse delta avec collection

Remarque : par défaut la réponse sera un delta sauf indication contraire dans le header Prefer.

Exemple 1 : ajout d'un item dans collection avec clé temporaire (ex : UUID)
```javascript
    {op : "add", path :"/collection/xxxx", value:{ prop:"propValue"}}
    // xxxx = id temporaire généré  côté appelant  (ex : UUID)

    // réponse :   MDR génére un nouveau id (99)
    {op: "replace", path:"/collection/xxxx/id", value:99 }
    {op: "replace", path:"/collection/99/parentId", value:"1"}
    {op: "replace", path:"/collection/99/_dtm", value: "2017-03-15T00:01:12.123Z" }
```

Exemple 2 : le même cas avec id spécifié par appelant
```javascript
    {op : "add", path :"/collection/99", value:{ id: 99, prop:"propValue"}}

    // réponse : 
    {op: "replace", path:"/collection/99/parentId", value:"1"}
    {op: "replace", path:"/collection/99/_dtm", value: "2017-03-15T00:01:12.123Z" }
```

Exemple 3 : le même cas sans clé spécifié par appelant
```javascript
    {op : "add", path :"/collection/-", value:{ prop:"propValue"}}

    // réponse : 
    {op: "replace", path:"/collection/-/id", value:99}
    {op: "replace", path:"/collection/99/parentId", value:"1"}
    {op: "replace", path:"/collection/99/_dtm", value: "2017-03-15T00:01:12.123Z" }
```

## 2. Traitement batch
Utilisation du format json-patch pour des opérations batch : 
```javascript
POST {baseUrl}/odata/json-patch-batch
```

La réponse est un json-patch.

Remarques : 
* La différence par rapport au PATCH d'un objet c'est qu'ici la racine représente le Namespace lui-même et chaque entité est assimilée à une collection. Exemple de path : /{entityName}/{id}/{prop.}.
* L'opération `test` qui est fonctionnellement équivalent à 'if-match' est gérée.

Exemple : 
```javascript
POST {hostname}/data/mdr/{namespace}/odata/json-patch-batch HTTP/1.1
```
```javascript
POST localhost/data/mdr/Banque/odata/json-patch-batch HTTP/1.1

[
     { "op": "test", path:"/User/10/_dtm", value: "2017-03-15T00:01:12.123Z" }
     { "op": "replace", "path": "/User/10/firstname", "value": "Jean" },
     { "op": "replace", "path": "/User/10/adresses/1/sheet", "value": "1 allée des écoles" },
     { "op": "replace", "path": "/User/10/comptes/1/solde", "value": 30000 }
]
```


## 3. Extensions pour l'historisation
Utilisation du JSON patch comme format d'historisation. La propriété `oldValue` est rajouté pour rendre réversible les modifications. En plus, l'opération remove est traduit par un archivage plutôt qu'une suppression.





*******

[Back to MDR](./MDR)

