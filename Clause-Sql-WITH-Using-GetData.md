## Definition

```typescript

interface IGetDataParameters {
    filter?: any;
    select?: string | string[];
    skip?: number;
    groupBy?: string | string[];
    having?: string | string[];
    limit?: number;
    sort?: string | string[];
    count?: boolean;
    entities?: {
       [key: string]: IGetDataParameters 
    },
    join?: (string | {
      entity: string;
      type?: 'expand' | 'inner' | 'left';
      alias?: string;
      condition?: {
         [localField: string]: string
      }
    })[]
}

public getData(entityName: any, options:IGetDataParameters, os?: IObjectStore): Promise<{ value: any[]; count: number;}> 
```
## Examples
### 01

```typescript

const data = container.getData(RVDossier, {
  entities: {
    aides: {
       entityName: 'RVDossierAideVente',
       select:['parentId', '$sum(montantOffertTTC) montant'],
       join: [
          {entity: 'lots', type: 'inner', condition: {parentId: 'parentId'}}
       ]
       groupBy: ['parentId']
    }
  },
  join: [
     {'enity':'aides', 'type': 'inner', condition:{ id: 'parentId'}  }
  ],
  select: ['id', 'aides.montant']
})
```

Sql: 

```sql
WITH aides 
     AS (SELECT parentid, 
                Sum(montantoffertttc) AS montant 
         FROM   RVDossierAideVente 
         GROUP BY parentid) 
SELECT id, 
       aides.montant 
FROM   RVDossier 
       INNER JOIN aides ON id = aides.parentid 
WHERE  aides.montant IS NOT NULL 
```

## 02
```sql
WITH [details] AS
  (SELECT [t1].[parentId],
          sum([t1].[amount]) AS [amount],
          [t2].[code] AS [code]
   FROM [TestOrderItem] AS [t1]
   INNER JOIN [TestItem] AS [t2] ON [t1].[itemCode] = [t2].[code])
SELECT [details].[code] AS [code],
       sum([details].[amount]) AS [amount]
FROM [TestOrder] AS [t1]
INNER JOIN [details] ON [t1].[id] = [details].[parentId]
GROUP BY [details].[code]
```
[Back to Boc](./Boc)