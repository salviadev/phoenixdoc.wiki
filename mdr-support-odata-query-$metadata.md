# Méta-données ($metadata)
l'option **$metadata** permet de récupérer les méta-données des entités sous format XML.

* Récupérer une collection de tous les entités d'un context
```
GET {hostname}/data/mdr/{namespace}/odata/$metadata
```

* Récupérer les méta-données d'une entité
```
GET {hostname}/data/mdr/{namespace}/odata/$metadata#entity 
// entity : une entité
```
```
GET {hostname}/data/mdr/{namespace}/odata/$metadata#Users 
// Méta-données de l'entité Users
```




[Back to Support odata options](./mdr-support-odata-options)