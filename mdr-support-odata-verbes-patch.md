# PATCH

Mettre à jour les propriétés d'une ressource par la méthode PATCH. La mise à jour est faite partiellement.

**Exemples :**
* Mettre à jour les propriétés d'un utilisateur : 

```
PATCH {hostname}/data/mdr/{namespace}/odata/Users(5)
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "email" : "jean@gmail.com"
}

```

Mettre à jour l'e-mail de Jean (identifié par 5)








[Back to Support odata verbes](./mdr-support-odata-verbes)
