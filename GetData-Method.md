## Definition

```typescript
interface FindResult {
    value: any[];
    count: number;
}
interface FindOptions {
    filter?: any;
    driverName?: string;
    select?: string | string[] | {
        field?: string;
        value?: any;
        schema?: any;
        alias?: string;
        params?: any;
    }[];
    skip?: number;
    groupBy?: string | string[];
    having?: any;
    limit?: number;
    sort?: string | string[];
    count?: boolean;
    entityName?: string;
    entities?: {
        [entity: string]: FindOptions;
    };
    join?: (string | {
        entity: string;
        type?: 'expand' | 'inner' | 'left' | 'union';
        alias?: string;
        condition?: {
            [localField: string]: string | {
                $value: any;
            };
        };
    })[];
    recursive?: {
        [localField: string]: string;
    };
}
public getData(constr: ModelObjectConstructor<ModelObject>, findOptions: FindOptions, storeName?: string): Promise<FindResult>
```
## Variantes

4 méthodes simplifiées et types:

```typescript
public getDataObjects<T>(constr: ModelObjectConstructor<ModelObject>, findOptions: FindOptions, storeName?: string): Promise<T[]>;
public getDataObject<T>(constr: ModelObjectConstructor<ModelObject>, findOptions: FindOptions, storeName?: string): Promise<T>;
public getDataValues<T>(constr: ModelObjectConstructor<ModelObject>, findOptions: FindOptions, storeName?: string): Promise<T[]>;
public getDataValue<T>(constr: ModelObjectConstructor<ModelObject>, findOptions: FindOptions, storeName?: string): Promise<T>;
```
Les méthodes getDataObject/getDataObjects retournent un objects ou une liste d'objets
Si le select comporte une seule colonne les méthodes getDataValue/getDataValues returnent une valeur ou une liste des valeurs

## Examples

* [Database model](#database-model)
* [Data](#data)
* [Basic Query](#basic-query)
* [Basic Query with `$field`](#basic-query-with-field)
* [Query with select](#query-with-select)
* [Query with sort](#query-with-sort)
* [Query with expand](#query-with-expand)
* [Query with join](#query-with-join)
* [Using aliases](#using-aliases)
* [Query with groupby](#query-with-groupby)
* [Pagination](#pagination)
* [Filters](#filters)
* [Variantes](#GetDataValue,GetDataObject)

### Database model
![](https://raw.github.com/salviadev/phoenixdoc/master/images/diagrams/Order.png)

### Data
Items:

| code  | title | price |
| --- | --- | ---: |
| car | Car | 100.00 |
| engine | Engine | 100.00 |

Orders:

| id  | totalAmount |
| --- | ---: |
| ORDER01 | 2000.00 |
| ORDER02 | 2000.00 |

Orders Items:

| id  | orderId | itemCode | quantity |
| --- | --- | --- | ---: |
| OI01 | ORDER01 | car | 1 |
| OI02 | ORDER01 | engine | 1 |
| OI03 | ORDER01 | car | 4 |
| OI04 | ORDER02 | car | 6 |
| OI05 | ORDER02 | engine | 5 |

### Basic Query

Code

```typescript
const items = await container.getData(Order, { filter: { id: 'ORDER01' } });
```
Result
```typescript
{ count: 1, value: [{ id: 'ORDER01', totalAmount: 2000 }] }
```
Sql
```sql
select [id], [totalAmount] from [Order] where [id] = 'ORDER01'
```
Odata URL
```
Order?$filter=id eq 'ORDER01'
```
### Basic Query with `$field`

Code

```typescript
const items = await container.getData(Order, { filter: { id: {$eq: { $field: 'id'}}}});
```
Result
```typescript
{ 
  count: 2,
  value: [
    { id: 'ORDER01', totalAmount: 2000 },
    { id: 'ORDER02', totalAmount: 2000 }
  ]
}
```
Sql
```sql
select [id], [totalAmount] from [Order] where [id] = [id]
```
Odata URL
```
Order?$filter=id eq id
```


### Query with select

Code

```typescript
const items = await container.getData(Order, { filter: { id: 'ORDER01' }, select: 'totalAmount' });
```
Result
```typescript
{ count: 1, value: [{ totalAmount: 2000 }] }
```
Sql
```sql
select [totalAmount] from [Order] where [id] = 'ORDER01'
```
Odata URL
```
Order?$filter=id eq 'ORDER01'&$select=totalAmount
```

### Query with sort

Code

```typescript
const items = await container.getData(Order, { 
  filter: { id: 'ORDER01' }, 
  select: 'totalAmount', 
  sort: 'id desc' 
});
```
Result
```typescript
{ count: 1, value: [{ totalAmount: 2000 }] }
```
Sql
```sql
select [totalAmount] from [Order] where [id] = 'ORDER01' order by id desc
```
Odata URL
```
Order?$filter=id eq 'ORDER01'&$select=totalAmount&$orderby=id desc
```


### Query with expand

Code

```typescript

const items = await container.getData(Order, {
    join: [{ entity: 'items', type: 'expand' }],
    select: 'id, items.id, items.itemCode',
    filter: {
        id: 'ORDER01',
        'items.itemCode': 'car'
    }
});

```
Result
```typescript
{
    count: 2,
    value: [{
        id: 'ORDER01', 
        items: [
            {
                id: 'OI01',
                itemCode: 'car'
            },
            {
                id: 'OI03',
                itemCode: 'car'
            }
        ]
    }]
}
```
Sql
```sql
SELECT (
     select (
         select [items].[id], [items].[itemCode] from [OrderItem] as [items] 
         where [Order].[id] = [items].[orderId] and [items].[itemCode] = 'car' FOR XML AUTO, TYPE
    ), [Order].[id] 
    from [Order] as [Order] where [Order].[id] = 'ORDER01' 
    FOR XML AUTO, TYPE, ROOT('root')
) as result
```
Odata URL
```
Order?$expand=items($filter=itemCode eq 'car',$select=id,itemCode)$filter=id eq 'ORDER01'&$select=id
```

### Query with join

Code

```typescript

const items = await container.getData(OrderItem, {
    join: [{ entity: 'parentObject', type: 'inner' }, { entity: 'item', type: 'inner' }],
    select: 'parentObject.id, item.price'
});

```
Result
```typescript
{ 
    count: 5, 
    value: [
        { parentObject_id: 'ORDER01', item_price: 100 }, 
        { parentObject_id: 'ORDER01', item_price: 100 }, 
        { parentObject_id: 'ORDER01', item_price: 100 }, 
        { parentObject_id: 'ORDER02', item_price: 100 }, 
        { parentObject_id: 'ORDER02', item_price: 100 }
    ] 
}
```
Sql
```sql
select [t3].[id] as [parentObject_id], [t2].[price] as [item_price] 
from [OrderItem] as [t1] 
inner join [Item] as [t2] on [t1].[itemCode] = [t2].[code] 
inner join [Order] as [t3] on [t1].[orderId] = [t3].[id] 
```
Odata URL
```
Order?innerJoin=parentObject,item&$select=parentObject_id,item_price
```

### Using aliases

Code

```typescript

const items = await container.getData(OrderItem, {
    join: [{ entity: 'parentObject', type: 'inner', alias: 'parent' }, { entity: 'item', type: 'inner', alias: 'detail' }],
    filter: {'parent.id': 'ORDER01' },
    select: 'parent.id parentId, detail.price'
});

```
Result
```typescript
{ 
    count: 3, 
    value: [
        { parentId: 'ORDER01', detail_price: 100 }, 
        { parentId: 'ORDER01', detail_price: 100 }, 
        { parentId: 'ORDER01', detail_price: 100 }
    ] 
}
```
Sql
```sql
select [t3].[id] as [parentId], [t2].[price] as [detail_price] 
from [OrderItem] as [t1] 
inner join [Item] as [t2] on [t1].[itemCode] = [t2].[code] 
inner join [Order] as [t3] on [t1].[orderId] = [t3].[id] 
where [t3].id = 'ORDER01'
```
Odata URL
```
Order?innerJoin=parentObject as parent,item as detail&$select=parent_id as parentId,detail_price
```

### Query with groupby

Code

```typescript

const items = await container.getData(OrderItem, {
    join: [{ entity: 'parentObject', type: 'inner' }, { entity: 'item', type: 'inner' }],
    groupBy: 'id',
    select: 'id, $sum(item.price) price'
});

```
Result
```typescript
{
    count: 2,
    value: [
        { parentObject_id: 'ORDER01', price: 300 },
        { parentObject_id: 'ORDER02', price: 200 }
    ]
}
```
Sql
```sql
select [t3].[id] as [parentObject_id], sum([t2].[price]) as [price] 
from [OrderItem] as [t1] 
inner join [Item] as [t2] on [t1].[itemCode] = [t2].[code] 
inner join [Order] as [t3] on [t1].[orderId] = [t3].[id] 
group by [t3].[id] 
```
Odata URL
```
Order?innerJoin=parentObject,item&groupby=parentObject_id&aggregate=parentObject_id,$sum(item_price) as price
```

### Pagination


Code

```typescript

const items = await container.getData(OrderItem, {
   skip: 2,
   limit: 2,
   count: true,
   select: 'itemCode, quantity'
});

```
Result
```typescript
{
    count: 5,
    value: [
        { itemCode: 'car', quantity: 4 },
        { itemCode: 'car', quantity: 6 }
    ]
}
```
Sql
```sql
select [itemCode], [quantity] from [TestOrderItem] 
order by [id] asc offset 2 rows fetch next 2 rows only 
```
Odata URL
```
Order?$select=itemCode,quantity&$skip=2&$top=2&$count=true
```

### Filters
For filters we use Mongodb filter syntax . 

```javascript
// (price === 0.99 || price === 1.99) && (sale === true || qty < 20)
{
    $and : [
        { $or : [ { price : 0.99 }, { price : 1.99 } ] },
        { $or : [ { sale : true }, { qty : { $lt : 20 } } ] }
    ]
}
```

```javascript
// price === 0.99 && parentObject.id === 10
{
    price: 0.99;
    'parentObject.id': 10
} 
```

```javascript
// qte === 1 || qte === 2
{
    qte: { $in: [1, 2] }
} 
```

```javascript
// qte !== 1 && qte !== 2
{
    qte: { $nin: [1, 2] }
} 
```

```javascript
// code.indexOf('fr') >= 0 - code contains 'fr'
{
    code: { $regex: 'fr' }
} 
```

```javascript
// qte > 3
{
    qte: { $gt: 3 }
} 
```

```javascript
// qte >= 3
{
    qte: { $ge: 3 }
} 
```
```javascript
// qte < 3 
{
    qte: { $lt: 3 }
} 
```

```javascript
// qte <= 3
{
    qte: { $lte: 3 }
} 
```

```javascript
// qte === 3 
{
    qte: { $eq: 3 }
} 
```

```javascript
// qte !== 3
{
    qte: { $ne: 3 }
} 
```
### GetDataValue,GetDataObject
1. Une seule valeur
```typescript
const idCommercialSrc = await c.getDataValue(RVCommercial, {
            filter: { refOperation: duplicationContext.operationSource.iddoss },
            select: ['id'],
});
```

2. Liste typée
```typescript
const data = await c.getDataObjects<{
            id: string;
            refTC?: string;
            refTT?: string;
            codeEvent: string;
        }>(RVCalendrier, {
            filter: { refOpe: idOpSrc },
            select: ['id', 'refTC', 'refTT', 'codeEvent'],
        });
```

Examples:

```typescript
const dataTiers = await container.getData(RVTiers, {
  select: 'code',
  filter: {
    libelle: { $regex: libelleTiers }
  }
});

const resultFilterAppels = await container.getData(RVAppelFond, {
  join: ['dossier.lots.lotImmo.trancheCommerciale'],
  select: 'code',
  filter: {
    'trancheCommerciale.operation': operation
  }
});
```

[Back to Boc](./Boc)