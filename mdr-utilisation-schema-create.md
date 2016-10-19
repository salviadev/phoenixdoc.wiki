# Créer un schéma d'entité

Dans la création d'une entité, on cherchera surtout à définir dans l'entité son nom, se(s) propriété(s), se(s) clé(s) primaire(s) ou se(s) relation(s) avec d'autre(s) entité(s). Éventuellement, ses indexes, ... Une entité est définit en format JSON.

**Exemples :** 
* Besoin : gestion des utilisateurs avec leurs différents comptes et leurs différentes adresses
* Model : on a trois entités l'entité User qui est en relation avec l'entité Address et l'entité Compte 

         |User| -(1..1)-------------------(1..*)-> |Address|

         |User| -(1..1)-------------------(1..*)-> |Compte|


#### Compte
***
Définition du compte : nom (Address), propriétés (numéro, solde, libellé, refUser), clé primaire (numero)

**Compte.json**
```json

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

#### Address
***
Définition de l'adresse : nom (Address), propriétés (numéro, solde, libellé, refUser), clé primaire (numero)

**Address.json**

```json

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

#### User
***
Définition de l'utilisateur : nom (Address), propriétés (numéro, solde, libellé, refUser), clé primaire (numero)

**User.json**

```json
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





[Back to Utilisation](./mdr-utilisation)