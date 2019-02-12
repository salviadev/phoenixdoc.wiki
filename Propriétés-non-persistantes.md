## Objectif
Ajouter des propriétés qui ne sont pas sauvegardes dans la base. La valeur peut être calculé par des règles métiers.

## Code typescript:
Dans le décorateur il faut ajouter **isCalculated = true**:
```typescript
// read write property initials    
@boc.PropertyInfo({        
  type: 'string',        
  title: 'Person',        
  isCalculated: true,    
})    
public get initials(): string {        
  return this.getProp('initials');    
}
public set_initials(value: string): Promise<boc.IRuleExecutionResult[]> {
  return this.setProp('initials', value);
}

```
Il ne faut pas ajouter ces propriétés dans le schéma json, car mdr ne sait pas les ignorer. Pour générer il faut utiliser le fichier js des extensions:

`bo-code-gen ./schema/Models ./src/lib/models -m Basic -n Basic -c ./schema/code-gen/config.js`

Le fichier config.js:

```javascript
exports.entities = {    
  Person: {        
    properties: {            
      initials: { 
        type: "string", 
        isCalculated: true 
      }        
    }    
  } 
}
```

[Back to Boc](./Boc)

