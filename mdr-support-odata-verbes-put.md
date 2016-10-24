# PUT

Mettre à jour les propriétés d'une ressource par la méthode PUT. La mise à jour est faite intégralement.

**Exemples :**
* Mettre à jour les propriétés d'un utilisateur : 

```
PUT {hostname}/data/mdr/{namespace}/odata/Users(5)
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "nom": "DURANT",
    "prenom" : "Jean",
    "age" : 21,
    "gender" : "Male",
    "email" : "jean@gmail.com"
}

```

Mettre à jour l'e-mail de Jean (identifié par 5)







[Back to Support odata verbes](./mdr-support-odata-verbes)
