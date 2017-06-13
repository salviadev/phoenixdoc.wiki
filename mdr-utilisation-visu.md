# Visualisation de schémas et de données

Pour la visualisation de ressources, la méthode GET du protocole http rentre en jeux. On utilise un client qui supporte cette méthode. Exemple, un simple navigateur (mozilla, internet explorer, chrome, ...) permet de faire la visualisation.

*************
#### Visualisation de schémas

* Plusieurs schémas :
```
http://localhost:7000/data/mdr/banque/odata/$entities
Visualisation des schémas de toutes les entités du namespace banque
```

* Un schéma :
```javascript
http://localhost:7000/data/mdr/banque/odata/$entities('Compte')
// Visualisation d'une entité à partir de son id
http://localhost:7000/data/mdr/banque/odata/$entities(id='Compte',_nameSpace='banque')
// Visualisation d'une entité à partir de sa clé primaire (id et _nameSpace)
```

#### Visualisation de données
```javascript
http://localhost:7000/data/mdr/banque/odata/Compte // Visualisation des comptes
http://localhost:7000/data/mdr/banque/odata/Compte(numero=10001) // Visualisation du compte 10001
```






[Aller plus loin ...](./mdr-support-odata-verbes-get)


 









[Back to Utilisation](./mdr-utilisation)