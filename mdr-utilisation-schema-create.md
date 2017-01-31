# Créer un schéma d'entité

Dans la création d'une entité, on cherchera surtout à définir dans l'entité son nom, se(s) propriété(s), se(s) clé(s) primaire(s) ou se(s) relation(s) avec d'autre(s) entité(s). Éventuellement, ses indexes, ... Une entité est définit en format JSON.

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json", // pour l'intellisence
    "name": "EntityName", // Nom de l'entité
    "type": "object", // Type de l'entité
    "title": "xxxx", // Libellé de l'entité
    "primaryKey": "prop1,prop2", // Clé primaire de l'entité
    "indexes": [/* Indexes sur des propriétés de l'entité */ ],
    "properties": { /* Propriétés de l'entités */ },
    "relations": { /* Relations de l'entité */ }, 
    "definitions": { /* Définitions */ }
}
```
## Propriétés d'entité
* Propriété simple
```javascript
{
    ...,
    "properties": { // Propriétés de l'entités
        "prop1": { 
           "type": "string", // Type (integer, number, string, boolean)
           "format": "code", // Format (int64, int16, money, code, memo, date, date-time, stream, reate, uuid, email, hostname, uri, regex, ipv4, ipv6)
           "title": "Matricule", // Titre
           "precision": 10, // Nombre de chiffre total
           "decimals": 2, // Nombre de chiffre après la décimale,
           "maxLength": 10, // Nombre maximum de caractères
           "minLength": 1, // Nombre minimum de caractères,
           "maximum": 10000, // Nombre maximal
           "minimum": 0, // Nombre minimal
           "exclusiveMaximum": true, // Strictement inférieur à maximum
           "exclusiveMinimum": true, // Strictement supérieur à minimum
           "enum": ["M", "F"], // enums (type: "string")
           "enumNames": ["Male", "Female"], // Libellés des enums
           "$ref": "#/definitions/def1" // pour référencer une définition
        },
        "prop2": { },
        ...
    },
    ...
}
```

* Propriété complexe de type object
```javascript
{
    ...,
    "properties": { // Propriétés de l'entités
        "prop1": { 
           "type": "object", // Type (object)
           "properties": {/* Propriétés de l'objet définies comme les propriétés de l'entité */}
           "title": "Address", // Titre
           "$ref": "#/definitions/def1" // pour référencer une définition
        },
        ...
    },
    ...
}
```

* Propriété complexe de type array
```javascript
{
    ...,
    "properties": { // Propriétés de l'entités
        "prop1": { 
           "type": "array", // Type (array)
           "title": "Children", // Titre
           "items": { // définition du type des items du array
               "type": "string", // Type (integer, number, string, boolean, object, array),
                ... / définit avec les mêmes options que les propriétés
           },
           "$ref": "#/definitions/def1" // pour référencer une définition
        },
        "prop2": { },
        ...
    },
    ...
}
```

## Relations d'entité

```javascript
{
    ...,
    "relations": { // Définitions de relation
        "relation1" : {
            "foreignEntity": "XXX", // L'entité en relation avec celui-ci 
            "foreignKey": "idXXX", // Clé étranger dans l'entité en relation avec celui-ci
            "key" : "prop1", // Clé correspondant à cette entité
            "multiplicity": "many", // Multiplicité ("many" | "one"). Par défaut "many"
            "inverseRel": "yyy" // Nom de la propriété de navigation inverse
        },
        "relation2" : {},
        ...
    }, 
    ...
}
```

## Définitions dans une entité
```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json", // pour l'intellisence
    "name": "EntityName", // Nom de l'entité
    "type": "object", // Type de l'entité
    "title": "EntityTitle", // Libellé de l'entité
    "primaryKey": "prop1", // Clé primaire de l'entité
    "indexes": [{"fields": "prop1 desc, prop2 desc", "unique": false}, {}], // Indexes sur des propriétés
    "properties": { // Propriétés de l'entités
        "prop1": { 
           "$ref": "#/definitions/def1" // pour référencer une définition
        },
        "prop2": { 
           "$ref": "#/definitions/def2"
        },
        "prop2": { 
            "type": "array",  
            "items": {"$ref": "#/definitions/def1"}
        },
        "prop3": {  
            "$ref": "#/definitions/def3"
        },
        ...
    },
    "definitions": { // Définitions : on peut définir ce qu'on veut
        "def1": { 
           "type": "object",
           "title": "Adress",
           "properties": {
                "rue": { "type": "string", "title": "Rue" },
                "ville": { "type": "string", "title": "Ville" }
           }
        },
        "def2": { 
           "type" : "string",
           "enum": ["M", "F"],
           "enumNames": ["Male", "Femelle"]
        },
        "def3": { 
           "type" : "array",
           "items": {"$ref": "#/definitions/def1"}
        },
        ...
    }
}
```

# Tous les mots clés possibles

```javascript
{
    "$schema" : "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json", // pour l'intellisence
    "name": "EntityName", // Nom de l'entité
    "type": "object", // Type de l'entité
    "title": "EntityTitle", // Libellé de l'entité
    "primaryKey": "prop1", // Clé primaire de l'entité
    "indexes": [{"fields": "prop1 desc, prop2 desc", "unique": false}, {}], // Indexes sur des propriétés
    "properties": { // Propriétés de l'entités
        "prop1": { 
           "name": "Prop1", // "Nom interne"
           "type": "string", // Type (integer, number, string, object, boolean, array, null)
           "format": "code", // Format (int64, int16, money, code, memo, date, date-time, stream, reate, uuid, email, hostname, uri, regex, ipv4, ipv6)
           "title": "Matricule", // Titre
           "precision": 10, // Nombre de chiffre total
           "decimals": 2, // Nombre de chiffre après la décimale,
           "maxLength": 10, // Nombre maximum de caractères
           "minLength": 1, // Nombre minimum de caractères,
           "maximum": 10000, // Nombre maximal
           "minimum": 0, // Nombre minimal
           "exclusiveMaximum": true,
           "exclusiveMinimum": true,
           "enum": ["M", "F"], // enumes (type: "string")
           "enumNames": ["Male", "Female"], // Libellés des enums
           "items": { // propriété de type array à définir },
           "$ref": "#/definitions/def1" // pour référencer une définition
        },
        "prop2": { },
        ...
    },
    "relations": { // Définitions de relation
        "relation1" : {
            "foreignEntity": "XXX", // L'entité en relation 
            "foreignKey": "idXXX", // Clé étranger dans l'entité en relation
            "key" : "prop1", // Clé correspondant à cette entité
            "multiplicity": "many", // Multiplicité ("many" | "one"). Par défaut "many"
            "inverseRel": "yyy" // Nom de la propriété de navigation inverse
        },
        "relation2" : {},
        ...
    }, 
    "definitions": { // Définitions 
        "def1": { /* On peut définir ce qu'on veut ici */},
        "def2": { /* On peut définir ce qu'on veut ici */},
    }
}
```

*************

**Exemples :** 
* Besoin : gestion des utilisateurs avec leurs différents comptes et leurs différentes adresses
* Model : on a trois entités. L'entité User est en relation avec l'entité Address et l'entité Compte 

         |User| -(1..1)-------------------(1..*)-> |Address|

         |User| -(1..1)-------------------(1..*)-> |Compte|


***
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

***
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

***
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