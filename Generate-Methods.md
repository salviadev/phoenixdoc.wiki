## Declare methods

Use `links` entry to declare methods: 

```json
{
    "type": "object",
    "name": "FactureView",
    "primaryKey": "id",
    "theme": "facture",
    "isTransient": true,
    "properties": {},
    "links": {
        "getTotal": {
            "returnType": "number"
        },
        "getFirstLine": {
            "returnType": "FactureLine",
            "imports": ["FactureLine"]
        },
        "calculate": {
        }
    }
}
```
For persistent entities use config file (by example schema/code-gen/accession.js) 

Generated code: 

```typescript

import * as boc from '@phoenix/boc';
import { FactureLine } from '../../../models/FactureLine';
@boc.ClsInfo({
    title: 'FactureView',
    primaryKey: ['id'],
    isTransient: true,
})
export class FactureView extends boc.BaseViewModel {
    public static defineRoles(): boc.IRoleDeclaration[] {
        return [
        ];
    }

    // read only property id
    @boc.PropertyInfo({
        jsFormats: ['integer'],
        type: 'integer',
        title: 'FactureView',
    })
    public get id(): number {
        return this.getProp('id');
    }

    // method getTotal
    public get getTotal(data?: any): Promise<number> {
        return this.callAction<number>('FactureView.getTotal', data);
    }

    // method getFirstLine
    public get getFirstLine(data?: any): Promise<FactureLine> {
        return this.callAction<FactureLine>('FactureView.getFirstLine', data);
    }

    // method calculate
    public get calculate(data?: any): Promise<void> {
        return this.callAction<void>('FactureView.calculate', data);
    }
}
```

## Implement a method

To implement a method as a rule, `actionId` of rule must be `ClassName.MethodName`. 

```typescript
export class FactureViewRules {
    @boc.Action({
        constr: FactureView,
        actionId: 'FactureView.getFirstLine',
    })
    public static async getFirstLineAsRule(target: FactureView, msg: boc.Message): Promise<FactureLine> {
        const lines = await target.lines.toArray();
        return lines[0];
    }
}
```

## Call a method

```typescript
  const firstLine = await facture.getFirstLine();
```



[Back to Boc](./Boc)