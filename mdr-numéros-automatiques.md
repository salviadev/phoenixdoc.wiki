## 1. Function `NextId()`
Offre la possibilité de générer une clé (integer) auto incrémenté. Par exemple, sur un POST si l'entité n'a pas de clé (id non renseigné) le MDR lui attribuera automatiquement un numéro unique croissant. Mais si sur le POST l'entité a une clé renseigné elle doit être unique sinon la requête sera rejeté. Donc, le client pourra obtenir le ou les prochains id : 

```javascript
GET .../odata/entity/NextId() // Obtenir le prochain id
GET .../odata/entity/NextId(range=3) // Obtenir le trois prochains ids
```

Exemple de réponse : 
```javascript
{
  first : 22,
  last : 22
}
```

***

[Back to MDR](./MDR)