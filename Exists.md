* [Listen in a view model to model changes](#listen-in-a-view-model-to-model-changes)
* [Listen in a standalone view (or model) to a one-to-one role changes](#listen-in-a-standalone-view-or-model-to-a-one-to-one-role-changes)
* [Listen in a standalone view (or model) to a one-to-many role changes](#listen-in-a-standalone-view-or-model-to-a-one-to-many-role-changes)

### Listen in a view model to model changes

`UserView` is a view of `DBUser`:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/accession/procedire.svg)

```typescript
class UserView extends boc.ViewModel<DBUser> {
  public get fullName(): string {
    return this.getProp('fullName');
  }
  public set_fullName(value: string): Promise<boc.IRuleExecutionResult[]> {
    return this.setProp('fullName', value);
  }
}
```
>To listen to model changes you use **path: '#model'**.

```typescript
class UserViewRules {
  @boc.ModelChanged({
      constr: UserView,
  })
  @boc.PropChange({
    constr: UserView,
    path: '#model',
    propName: ['firstName', 'lastName'],
  })
  private async calculateFullName(target: UserView) {
     const user = target.model;
     const fullName: string[] = [];
     if (user && user.firstName)
       fullName.push(user.firstName);
     if (user && user.lastName)
       fullName.push(user.lastName);
     target.set_fullName(fullName.join(' '));
  }
}
```
### Listen in a standalone view (or model) to a one-to-one role changes

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/listeners/edituserview.png)

```typescript
export class EditUserView extends boc.BaseViewModel {
  public static defineRoles(): boc.IRoleDeclaration[] {
    return [
      // relation user
      {
        constr: boc.TransientHasOne,
        settings: {
          roleProp: 'user',
          oppositeConstr: DBUser,
        }
      },
    ]
  }
  public get fullName(): string {
    return this.getProp('fullName');
  }
  public set_fullName(value: string): Promise<boc.IRuleExecutionResult[]> {
    return this.setProp('fullName', value);
  }
  // ...
}
```

>To listen to role changes you have to register a listener:  **user.registerListener(target, 'currentUser');**. 

```typescript
class EditUserViewRules {
  @boc.RoleChange({
      constr: EditUserView,
      propName: 'user',
  })
  private static async userChanged(target: EditUserView, msg: boc.Message) {
     const c = target.container;
     const user: DBUser = c.getInMemByRef(msg.data.opposite);
     if (msg.kind === boc.MessageType.Link) {
       user.registerListener(target, 'currentUser');
       await this.calculateFullName(target);
     } else if (msg.kind === boc.MessageType.Unlink) {
       user.unregisterListener(target, 'currentUser');
       await this.calculateFullName(target);
     }
  }
  
  @boc.PropChange({
    constr: EditUserView,
    path: 'currentUser',
    propName: ['firstName', 'lastName'],
  })
  private async calculateFullName(target: UserView) {
     const user = await target.user();
     const fullName: string[] = [];
     if (user && user.firstName)
       fullName.push(user.firstName);
     if (user && user.lastName)
       fullName.push(user.lastName);
     target.set_fullName(fullName.join(' '));
  }
}
```
### Listen in a standalone view (or model) to a one-to-many role changes

`OrderView` is a view of `Order`:

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/listeners/orderview.png)

>To listen to a one-to-many role changes use `listen`: **order.orders.listen('orders');**. 

```typescript
class OrderViewRules {
  @boc.ModelChanged({
      constr: OrderView,
  })
  private static async modelChanged(target: OrderView, msg: boc.Message) {
     const order = target.model;
     if (order) {
       order.orders.listen('orders');
       const orders = await order.orders.toArray();
       const total = orders.reduce((order1, order2) => order1.amount + order2.amount);
       await target.set_totalAmount(total);
     }
  }
  
  @boc.PropChange({
    constr: OrderView,
    path: '#model/orders',
    propName: ['amount'],
  })
  private async calculateTotalAmount(target: Order, msg: boc.Message) {
      await target.set_totalAmount(target.total + (msg.newValue || 0) - (msg.oldValue || 0));
  }
  
  @boc.RoleChange({
    constr: OrderView,
    path: '#model',
    propName: ['orders'],
  })
  private async addOrRemoveOrdersItem(target: Order, msg: boc.Message) {
      const orderItem = target.container.getInMemByRef(msg.data.opposite) as OrderItem;
      if (msg.kind === boc.MessageType.Link) {
        await target.set_totalAmount(target.total + (orderItem.amount || 0));
      } else if (msg.kind === boc.MessageType.UnLink) {
        await target.set_totalAmount(target.total - (orderItem.amount || 0));
      }
  }
}
```

[Back to Boc](./Boc)