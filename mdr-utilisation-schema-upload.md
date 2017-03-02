# Gérer des entités sur le MDR
Dans cette gestion, on est amené à créer, modifier et supprimer des entités. Pour y parvenir, on inter-agit avec le MDR à l'aide de l'outil curl. Les schémas d'entités sont dans des fichiers json.

### Créer une entité (POST) : 

```javascript
curl  -H "Content-Type: application/json" --data @Users.json -X POST "http://localhost:7000/data/mdr/banque/odata/$entities"
```

Avec curl, on fait une requête POST en passant le nom du fichier schéma de l'entité

Attention ! si l'entité existe, il est modifié

### Mettre à jour une entité (PUT) : 

```javascript
curl  -H "Content-Type: application/json" --data @Users.json -X PUT "http://localhost:7000/mdr/data/banque/odata/$entities('User')"
```

Avec curl, on fait une requête PUT en passant le nom du fichier schéma mis à jour de l'entité

POST permet aussi de faire la même chose. Donc, on peut utiliser le POST pour cette tâche.

### Supprimer une entité (DELETE) :

```javascript
curl -X DELETE  "http://localhost:7000/data/mdr/banque/odata/$entities('User')"
```

Avec curl, on fait une requête DELETE pour supprimer l'entité


**********************
### Paramètre manuelUpdate
Dans le requête POST et PUT, on peut aussi utiliser le paramètre manuelUpdate à true. Par défaut, il est à false.
Il permet de dire au MDR de ne pas mettre à jour la table physique de l'entité dans le SGBD mais seulement le modèle (schéma).
La mise à jour de la est fait par la suite sur le SGBD lui même.

```javascript
curl  -H "Content-Type: application/json" --data @Users.json -X POST "http://localhost:7000/data/mdr/banque/odata/$entities?manuelUpdate=true"
```


 









[Back to Utilisation](./mdr-utilisation)