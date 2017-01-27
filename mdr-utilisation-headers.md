# Options

## Entêtes de requête
***
Possibilités de rajouter différentes entêtes dans les requêtes

#### 1. refer-metadata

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






[Back to Utilisation](./mdr-utilisation)