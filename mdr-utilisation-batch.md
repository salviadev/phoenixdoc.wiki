# Traitement batch
Utilisation du format [json-patch](./mdr-support-json-patch-historisation) pour des opérations batch : 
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
Content-Type: application/json-patch+json

[
     { "op": "replace", "path": "/User/10/firstname", "value": "Jean" },
     { "op": "replace", "path": "/Address/10/sheet", "value": "1 allée des écoles" },
     { "op": "replace", "path": "/Compte/3/solde", "value": 30000 }
]
```


************


[Back to Utilisation](./mdr-utilisation)