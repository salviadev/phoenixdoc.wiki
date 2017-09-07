# Gérer le format de retour de la requête HTTP Get many
l'option **$format** permet d'obtenir le résultat sous l'un des format suivant : 
  * text/csv
  * fichier gzip

Synthaxe : 

**$format=text/csv** // retourne text csv 

**$format=csv.gzip** // retourne un fichier csv gzipped

**$format=gzip** // retourne un fichier json gzipped


```
GET {hostname}/data/mdr/{namespace}/odata/Users?$format=text/csv
```






[Back to Support odata options](./mdr-support-odata-options)