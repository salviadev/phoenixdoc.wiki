
Select operations from "classeur" Ile de France'

Code

```typescript
const data = await target.container.getData(OPOperation,{
  entities: {
    ua: {
      entityName: 'CAUniteOrga',
      select: ['code', 'refParent', 'libelle'],
      recursive: { code: 'refParent' },
      filter: { libelle: 'Ile de France' }
    }
  },
  join: [{ entity: 'ua', type: 'inner', condition: { classeur: 'ua.code' } }],
  select: ['code', 'libelle', 'ua.libelle'],
  sort: ['libelle'],
});
```

Sql

```sql
WITH [ua] 
     AS (SELECT [code], 
                [refparent], 
                [libelle] 
         FROM   [cauniteorga] 
         WHERE  [libelle] = 'Ile de France' 
                AND [tenantid] = 1 
         UNION ALL 
         SELECT [t1_child].[code], 
                [t1_child].[refparent], 
                [t1_child].[libelle] 
         FROM   [cauniteorga] AS [t1_child] 
                INNER JOIN [ua] 
                        ON [ua].[code] = [t1_child].[refparent] 
         WHERE  [t1_child].[tenantid] = 1) 
SELECT [t1].[code], 
       [t1].[libelle], 
       [ua].[libelle] AS [ua_libelle] 
FROM   [opoperation] AS [t1] 
       INNER JOIN [ua] 
               ON [t1].[classeur] = [ua].[code] 
WHERE  [t1].[tenantid] = 1 
```
[Back to Boc](./Boc)
