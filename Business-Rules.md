## Introduction
Advantages of a Rule Engine over hand coded "if...then" approaches:

* Declarative Programming (Rule engines allow you to say "What to do" not "How to do it").
* Logic and Data Separation
* Centralization of Knowledge
* Understandable Rules

## Rule triggers
* After a property changed 
* After an object is created or loaded from server (`"$events.created`, `$events.loaded`)
* Before an object is saved (`$events.saving`)

## Types of rules
* Validation 
* Propagation

## Rules loading
* From `rules` entry in schema
* From serveur if `loadRules` (schema)  is true  

## Rules structure

* `name` - name of rule
* `description` - a short description 
* `expression` - code source (javascript) of the rule
* `triggers` - rule triggers 
* `ruleType` - type of the rule (validation or propagation)
* `entities` - rule applies to these entities

## Rule in detail
### Instance `o`
### Context `ctx`

## Debugging

To debug rule execution and to see rule triggers add `$showRules=1` to page address

`http://salviadev.github.io/demos/rules.html?$showRules=true`  

## Examples

* `fullName` is calculated when l'object is loaded and when `lastName` or `fullName` changed:
*  Minimal age of user is 14:

```json
{
    "type": "object",
    "name": "User",
    "properties": {
        "firstName": {
            "type": "string",
            "title": "First Name"
        },
        "lastName": {
            "type": "string",
            "title": "Last Name"
        },
        "fullName": {
            "type": "string",
            "title": "Full Name"
        },
        "birthdate": {
            "type": "string",
            "title": "Birthdate",
            "format": "date",

        }

    },
    "states": {
        "fullName": {
            "isReadOnly": true
        },
        "birthdate": {
            "isMandatory": true
        }
    },
    "links": {
        "validate": {
            "title": "validate"
        }
    },
    "loadRules": false,
    "rules": [
        {
            "name": "RP_001",
            "description": "Calculate full name",
            "expression": "var a = []; o.firstName && a.push(o.firstName); o.lastName && a.push(o.lastName.toUpperCase()); o.fullName = a.join(' ');",
            "triggers": "$events.created, $events.loaded, lastName, firstName",
            "ruleType": "propagation",
            "entities": [{ "entity": "User" }]

        },
        {
            "name": "RV_001",
            "description": "FullName is required.",
            "expression": "o.lastName || o.firstName",
            "triggers": "lastName, firstName",
            "errorMsg": "Full Name is required.",
            "ruleType": "validation",
            "entities": [{ "entity": "User" }]

        },
        {
            "name": "RV_002",
            "description": "Minimal age is 14 years.",
            "condition": "o.birthdate",
            "expression": "var d = ctx.date(o.birthdate), now = new Date();  d.setFullYear(d.getFullYear() + 14); return d.toISOString() <= now.toISOString().substr(0,10); ",
            "triggers": "birthdate",
            "errorMsg": "Minimal age is 14 years.",
            "ruleType": "validation",
            "entities": [{ "entity": "User" }]

        }

    ]

}
```

[Demo](http://salviadev.github.io/demos/rules.html?$showRules=true)

[Back to UX Home](./UX)