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
    a1: {
       entityName: 'RVDossier',
       select:[{field: 'code', alias: 'code'}, {value: 'First Line', alias: 'title', schema: { type: 'string'}],
       filter:{ code: '0000001'},
    },
    a2: {
       entityName: 'RVPoseOption',
       select:[{field: 'code', alias: 'code'}, {value: 'Second Line', alias: 'title', schema: { type: 'string'}}],
       filter:{ code: '0000001'},
    }
  },
  join: [
     {'entity':'a1', 'type': 'union' },
     {'entity':'a2', 'type': 'union' }
  ],
  sort: 'title'
})
```

Sql: 

```sql
WITH a1 AS (SELECT code as code, 'First Line' as title
FROM RVDossier where code = '0000001'),
a2 AS (SELECT code as code, 'Second Line' as title 
FROM RVPoseOption where code = '0000001'),
select * from a1 union all (select * from a2) order by title
```


[Back to Boc](./Boc)