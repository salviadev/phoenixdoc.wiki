## Listeners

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
Calculate `fullName` : 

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
  public async calculateFullName(target: UserView) {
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
### Listen in a standalone for a role changes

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

Calculate `fullName` : 

```typescript
class EditUserViewRules {
  @boc.Link({
      constr: EditUserView,
  })
  @boc.PropChange({
    constr: EditUserView,
    path: 'currentUser',
    propName: ['firstName', 'lastName'],
  })
  public async calculateFullName(target: UserView) {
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



[Back to Boc](./Boc)