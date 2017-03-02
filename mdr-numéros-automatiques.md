## 1. Fonction `NextId()`
Offre la possibilité de générer une ou plusieurs clé(s) (integer) auto incrémenté(s). Par exemple, sur un POST si l'entité n'a pas de clé (id non renseigné) le MDR lui attribuera automatiquement un numéro unique croissant. Mais si sur le POST l'entité a une clé renseigné, elle doit être unique sinon la requête sera rejeté. 

Donc avec cette fonction, le client pourra obtenir le ou les prochains id : 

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

## 2. Auto-expand
Auto-expand par le header de la requête (GetOne, Post, Put ou Patch). Obtenir un objet avec toutes les propriétés complexes auto-expanded en précisant dans le header de la requête la préférence `Prefer : return-content; auto-expand` :

```javascript
GET .../odata/entity(1)
Prefer: return-content; auto-expand
```
***

[Back to MDR](./MDR)