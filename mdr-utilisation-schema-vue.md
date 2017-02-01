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
           "generic": "SELECT * FROM User, Banque WHERE Banque.solde > 1000000" // Source : Une requête ou référence vers un fichier script. 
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
* Besoin : gestion des utilisateurs avec leurs différents comptes et leurs différentes adresses
* Model : on a trois entités. L'entité User est en relation avec l'entité Address et l'entité Compte 

         |User| -(1..1)-------------------(1..*)-> |Address|

         |User| -(1..1)-------------------(1..*)-> |Compte|


### Compte
Définition du compte : nom (Compte), propriétés (numéro, solde, libellé, refUser), clé primaire (numero)

```javascript

{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "name": "Compte",
    "type": "object",
    "title": "Compte",
    "properties": {
        "numero" : { "type": "integer", "title" : "Numéro" },
        "solde": { "type": "number", "format": "money",  "title": "Solde"},
        "libelle" : { "type": "string", "title": "Libellé" },
        "refUser": { "type": "string", "format": "code"}
    },
    "primaryKey": "numero"
}

```
**Compte.json**


### Address

Définition de l'adresse : nom (Address), propriétés (numéro, rue, code postal, ville, pays, refUser), clé primaire (numero, rue, code postal)

```javascript

{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "name": "Address",
    "type": "object",
    "title": "Adresse",
    "properties": {
        "numero" : { "type": "integer", "title" : "Numéro" },
        "rue": { "type": "string",  "title": "Rue"},
        "codePostal" : { "type": "integer", "title": "Code postal"},
        "ville" : { "type": "string", "title": "Ville" },
        "pays" : { "type": "string", "title" : "Pays" },
        "refUser": { "type": "string", "format": "code"}
    },
    "primaryKey": "numero,rue,codePostal"
}

```
**Address.json**


### User

Définition de l'utilisateur : nom (User), propriétés (matricule, nom, prénom, age, salaire, genre), clé primaire (matricule), relations (comptes, adresses)

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "name": "User",
    "type": "object",
    "title": "Utilisateur",
    "properties": {
        "matricule": { "type": "string", "format": "code", "title": "Matricule"},
        "nom" : { "type": "string", "title": "Nom"},
        "prenom" : { "type": "string", "title": "Prénom" },
        "age" : { "type": "integer", "title" : "Age" },
        "salaire" : { "type": "number", "format": "money", "title": "Salaire" },
        "gender": { "$ref": "#/definitions/GenderDef"}
    },
    "primaryKey": "matricule",
    "relations": {
        "adresses" : {
            "foreignEntity": "Address",
            "foreignKey": "refUser",
            "key" : "matricule",
            "multiplicity": "many",
            "inverseRel": "user" 
        },
        "comptes" : {
            "foreignEntity": "Compte",
            "foreignKey": "refUser",
            "key" : "matricule",
            "multiplicity": "many",
            "inverseRel": "user" 
        }
    }, 
    "definitions": {
        "GenderDef": {
            "title": "Genre",
            "type": "string", 
            "enum": ["m", "f"], 
            "enumNames": ["Masculin", "Féminin"]
        }
    }
}
```
**User.json**

*************

* **"$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json"** : cette ligne (présent dans les schéma d'entité) permet d'avoir l'intellisence sur l'ensemble de mot clés possibles à la création des schémas d'entité : c'est de l'aide !






[Back to Utilisation](./mdr-utilisation)