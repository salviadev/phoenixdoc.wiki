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
* Propegation


[Demo](http://salviadev.github.io/demos/rules.html?$showRules=true)

[Back to UX Home](./UX)