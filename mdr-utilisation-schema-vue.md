# Créer un schéma d'entité

Dans la création d'une vue, on cherchera surtout à définir dans la vue son nom, se(s) propriété(s), ses tables sources et la requête  avec d'autre(s) entité(s). Éventuellement, ses indexes, ... Une entité est définit en format JSON.

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json", // pour l'intellisence
    "name": "EntityName", // Nom de l'entité
    "title": "xxxx", // Libellé de l'entité
    "type": "object", // Type de l'entité
    "subType": "view", // Spécifié que c'est une vue (Obligatoire)
    "version": "1.0.0" // Version (obligatoire)
    "view": { /* sources de données de la vue  */ }
    "primaryKey": "prop1,prop2", // Clé primaire de l'entité
    "properties": { /* Propriétés de l'entités */ },
    "relations": { /* Relations de l'entité */ }, 
    "definitions": { /* Définitions */ }
}
```
## 1. Propriétés d'entité ([voir ici](./mdr-utilisation-schema-create))
## 2. Clé primaire d'entité ([voir ici](./mdr-utilisation-schema-create))
## 3. Relations d'entité ([voir ici](./mdr-utilisation-schema-create))
## 4. Définitions dans une entité ([voir ici](./mdr-utilisation-schema-create))
## 5. Définition de sources de données de la vue
Dans cette partie, il est question de définir la requête de la view ou une référence vers un fichier script (Ne pas oublier tenantId). Et à titre d'information les entités que composent la vue.

```javascript
{
    ...,
    "view": { // sources de données de la vue
        "body": { // Définit le source de la vue
           "generic": "SELECT * FROM User, Banque WHERE User.matricule = Banque.idUser AND Banque.solde > 1000000" // Source : Une requête ou référence vers un fichier script. 
           "mssql": "...", // Source définit comme generic.
           "postgreSql": "..." // Source définit comme generic
        },
        "sources": ["User", "Banque"] // tables sources à titre d'information
    },
    ...
}
``` 

Remarques : 
* `generic` peut aussi être un tableau dont les items seront concaténés. Notamment, si la requête est longue (`"generic": ["SELECT *", " FROM User, Banque", " WHERE Banque.solde > 1000000"]`. 
* `mssql` ou `postgreSql` utilisés pour une source spécifique SGBD. Mais `generic` est prioritaire par rapport `mssql` ou `postgreSql` s'il est définit.
* la `référence vers un fichier script` est définit comme `{namespace}/{tenantId}/nom_script`. Le script peut contenir juste la requête sous la forme d'une chaîne. Le script est exécuté !


*************

**Exemples :** 

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "name": "Vue_de_riches",
    "title": "Les utilisateurs riches",
    "type": "object",
    "subType": "view",
    "version": "1.0.0"
    "view": {
        "body": { 
           "generic": "SELECT matricule, nom, prenom FROM User, Banque WHERE User.matricule = Banque.idUser AND Banque.solde > 1000000"
        },
        "sources": ["User", "Banque"]
    },
    "primaryKey": "prop1,prop2", 
    "properties": {
        "matricule": { "type": "string", "format": "code", "title": "Matricule"},
        "nom" : { "type": "string", "title": "Nom"},
        "prenom" : { "type": "string", "title": "Prénom" }
    }
}
```
*************

* **"$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json"** : cette ligne (présent dans les schéma d'entité) permet d'avoir l'intellisence sur l'ensemble de mot clés possibles à la création des schémas d'entité : c'est de l'aide !






[Back to Utilisation](./mdr-utilisation)