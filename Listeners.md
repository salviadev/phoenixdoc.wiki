* [Listen in a view model to model changes](#listen-in-a-view-model-to-model-changes)
* [Listen in a standalone view (or model) to a one-to-one role changes](#listen-in-a-standalone-view-or-model-to-a-one-to-one-role-changes)
* [Listen in a standalone view (or model) to a one-to-many role changes](#listen-in-a-standalone-view-or-model-to-a-one-to-many-role-changes)

### Listen in a view model to model changes

`UserView` is a view of `DBUser`:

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

>To listen to role changes you have to register a listener **user.registerListener(target, 'currentUser');**. 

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
    path: 'currentUser', // 'currentUser' was set on RoleChange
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


[Back to Boc](./Boc)