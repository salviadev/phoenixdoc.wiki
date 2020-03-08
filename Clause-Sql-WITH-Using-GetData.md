## Definition

```typescript

interface IGetDataParameters {
    filter?: any;
    select?: string | string[] | {
        field?: string;
        value?: any;
        schema?: any;
        alias?: string;
    }[];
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

public getData(entityName: any, options:IGetDataParameters, dataStore?: string): Promise<{ value: any[]; count: number;}> 
```
## Examples
### 01

Code: 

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
     {'entity':'aides', 'type': 'inner', condition:{ id: 'parentId'}  }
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

Model:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/diagrams/with.png)

Code: 

```typescript

const data = container.getData(Order, {
  entities: {
    details: {
      entityName: 'OrderItem',
      join: [{ entity: 'item', type: 'inner' }],
      select: ['parentId', '$sum(amount) amount', 'item.code code']
    }
  },
  join: [{'entity':'details', 'type': 'inner',  condition: { id: 'details.parentId' }  }]
  groupBy: 'details.code',
  select: ['details.code code', '$sum(details.amount) amount']
})
```
Sql: 
```sql
WITH [details] AS
  (SELECT [t1].[parentId],
          sum([t1].[amount]) AS [amount],
          [t2].[code] AS [code]
   FROM [OrderItem] AS [t1]
   INNER JOIN [Item] AS [t2] ON [t1].[itemCode] = [t2].[code])
SELECT [details].[code] AS [code],
       sum([details].[amount]) AS [amount]
FROM [Order] AS [t1]
INNER JOIN [details] ON [t1].[id] = [details].[parentId]
GROUP BY [details].[code]
```

## 03

Model:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/diagrams/with.png)

Code: 

```typescript

const data = container.getData(Order, {
  entities: {
    tt: {
      entityName: 'Order',
      join: [{ entity: 'item.items', type: 'inner' }],
      select: [
        { field: '$row_number()', alias: 'rn', params: { partition: 'items.item.code', sort: 'id, items.id desc' } },
        { field: 'id' },
        { field: 'items.id' },
        { field: 'items.item.code' }
      ],
      sort: 'id, items.id, items.item.code'
    }
  },
  join: [{ 'entity': 'tt', 'type': 'inner', condition: { id: 'tt.id' } }]
  select: ['tt.rn', 'id'],
  filter: { 'tt.rn': 1 }
});
```
Sql: 
```sql
WITH [tt] 
     AS (SELECT Row_number() 
                  OVER( 
                    partition BY [t3].[code] 
                    ORDER BY [t1].[id], [t2].[id] DESC) AS [rn], 
                [t1].[id], 
                [t2].[id]                               AS [items_id], 
                [t3].[code]                             AS [item_code] 
         FROM   [Order] AS [t1] 
                INNER JOIN [OrderItem] AS [t2] 
                        ON [t1].[id] = [t2].[orderid] 
                INNER JOIN [Item] AS [t3] 
                        ON [t2].[itemcode] = [t3].[code]) 
SELECT [tt].[rn] AS [tt_rn], 
       [t1].[id] 
FROM   [Order] AS [t1] 
       INNER JOIN [tt] 
               ON [t1].[id] = [tt].[id] 
WHERE  [tt].[rn] = 1 
```

[Back to Boc](./Boc)