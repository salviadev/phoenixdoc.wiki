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

 ```typescript
@boc.ObjectInit({
  constr: OrderView
})
public static async init(target: OrderView, msg: boc.Message) {
  // Load or create order
  const order = (msg.data && msg.data.orderId) ?
    await target.container.getOne<Order>(Order, { id: msg.data.orderId }) :
    await target.container.creatNew<Order>(Order);
  await target.set_model(order);
}

@boc.Action({
  constr: OrderView,
   actionId: 'orders.add,
})
public static async addItemToOrder(target: OrderView, msg: boc.Message): Promise<void> {
  const c = target.container;
  if (target.model) {
      const orderItem = await c.createNew<OrderItem>(OrderItem);
      await target.model.orders.link(orderItem);
  }
}
```


[Back to Boc](./Boc)