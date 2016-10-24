# Visualisation de schémas et de données

Pour la manipulation de ressources, les méthodes du protocole http (GET, POST, PUT, PATCH, DELETE) rentre en jeux. On utilise un client qui supporte ces méthodes. Exemple, un simple navigateur (mozilla, internet explorer, chrome, ...) permet de faire une requête GET (visualisation).

*************
#### Visualisation de schémas

* Plusieurs schémas :
```
http://localhost:7000/data/mdr/banque/odata/$entities
Visualisation des schémas de toutes les entités du namespace banque
```

* Un schéma :
```
http://localhost:7000/data/mdr/banque/odata/$entities(id='Compte',_nameSpace='banque')
Visualisation d'une entité à partir de sa clé primaire (id et _nameSpace)
```

#### Visualisation de données
```
http://localhost:7000/data/mdr/banque/odata/Compte // Visualisation des comptes
http://localhost:7000/data/mdr/banque/odata/Compte(numero=10001) // Visualisation du compte 10001
```
[Aller plus loin ...](./mdr-support-odata-verbes-get)


 









[Back to Utilisation](./mdr-utilisation)