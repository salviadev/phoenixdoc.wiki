### Introduction
We want to build a form that allow to create or modify orders.
We start by defining the database model.

### Database model

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/listeners/order.png)


### View model

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/listeners/orderview-edit.png)

OrderView.json: 
```json
{
    "type": "object",
    "title": "Order form",
    "name": "OrderView",
    "primaryKey": "id",
    "theme": "orders",
    "model": "Order",
    "serializeDirectives": [
        "orders"
    ],
    "mappingDef": [
        {
            "from": "#model",
            "mappings": [
                "customer",
                "orderDate"
            ]
        }
    ],
    "properties": {
        "id": {
            "type": "number",
            "title": "Id"
        }
    },
    "relations": {
        "orders": {
            "type": "hasMany",
            "aggregationKind": "none",
            "model": "OrderViewItem",
            "syncSource": "orders"
        }
    }
}
```

> We use **`"syncSource": "orders"`** to synchronize the relationship `orders` (beetween views) with the relationship `orders` beetween models.

OrderItemView.json

```json
{
    "type": "object",
    "name": "OrderItemView",
    "primaryKey": "id",
    "theme": "orders",
    "model": "OrderItem",
    "mappingDef": [
        {
            "from": "#model",
            "mappings": [
                "itemCode",
                "amount",
                "quantity"
            ]
        }
    ],
    "properties": {
        "id": {
            "type": "number",
            "title": "Id"
        }
    }
}
```

### Rules

 


[Back to Boc](./Boc)