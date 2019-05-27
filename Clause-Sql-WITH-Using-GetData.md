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

public getData(entityName: any, options:IGetDataParameters): Promise<{ value: any[]; count: number;}> 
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
       LEFT OUTER JOIN aides ON id = aides.parentid 
WHERE  aides.montant IS NOT NULL 
```

# MDR

Add  a new route

POST /odata/



