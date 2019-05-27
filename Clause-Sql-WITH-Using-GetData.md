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

## Example 01

``typescript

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
    entityName: ?: string,
    join?: (string | {
      entity: string;
      type?: 'expand' | 'inner' | 'left';
      alias?: string;
      condition?: {
         [localField: string]: string
      }
    })[]
}

const data = container.getData(RVDossierLot, {
  entities: {
    lots: {
       entityName: 'RVDossierLot',
       select: ['id', "refLot", "parentId"],
    },
    aides: {
       entityName: 'RVDossierAideVente',
       select:['$sum(montantOffertTTC) montant'],
       join: [
          {entity: 'lots', type: 'inner', condition: {parentId: 'parentId'}}
       ]
       groupBy: ['parentId']
    }
  },
  join: {
     
  }
})
```

``sql
WITH aides 
     AS (SELECT parentid, 
                Sum(montantoffertttc) AS montant 
         FROM   RVDossierAideVente 
         GROUP  BY parentid) 
SELECT id, 
       aides.montant 
FROM   RVDossier 
       LEFT OUTER JOIN aides ON id = aides.parentid 
WHERE  aides.montant IS NOT NULL 
``


