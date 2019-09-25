## Listeners

### Listen in a view to model changes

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



[Back to Boc](./Boc)