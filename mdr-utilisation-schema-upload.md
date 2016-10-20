# Gérer des entités sur le MDR
Dans cette gestion, on est amené à créer, modifier et supprimer des entités. Pour y parvenir, on inter-agit avec le MDR à l'aide de l'outil curl. Les schémas d'entités sont dans des fichiers json.

### Créer une entité (POST) :    
`curl  -H "Content-Type: application/json" --data @Users.json -X POST "http://localhost:7000/data/mdr/banque/odata/$entities"`

Avec curl, on fait une requête POST en passant le nom du fichier schéma de l'entité

Attention ! si l'entité existe, il est modifié

### Mettre à jour une entité (PUT) : 

`curl  -H "Content-Type: application/json" --data @Users.json -X PUT "http://localhost:7000/mdr/data/banque/odata/$entities('User')"`

Avec curl, on fait une requête PUT en passant le nom du fichier schéma mis à jour de l'entité

POST permet aussi de faire la même chose. Donc, on peut utiliser le POST pour cette tâche

### Supprimer une entité :

`curl -X DELETE  "http://localhost:7000/data/mdr/banque/odata/$entities('User')"`

Avec curl, on fait une requête DELETE pour supprimer l'entité

 









[Back to Utilisation](./mdr-utilisation)