# Créer un schéma d'entité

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