# POST

Création de ressource. 

**Exemples :**
* Créer un utilisateur  : 

```
POST {hostname}/data/mdr/{namespace}/odata/Users
OData-Version: 4.0
Content-Type: application/json;odata.metadata=minimal
Accept: application/json

{
    "nom": "DURANT",
    "prenom" : "Jean",
    "age" : 21,
    "gender" : "Male",
    "email" : "jean.durant@example.com"
}

```

Ajout d'un nouvelle utilisateur Jean Durant






[Back to Support odata verbes](./mdr-support-odata-verbes)