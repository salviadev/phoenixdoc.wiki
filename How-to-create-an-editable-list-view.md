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
    "$schema": "http://phenix.salviadeveloppement.com/json-schema/mdr-schema.json",
    "version": "1.0.0",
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
            "title": "Id",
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


[Back to Boc](./Boc)