Use `level` to 

In the following example on deleting `FirstRule` is executed before `SecondRule` because `FirstRule.level > SecondRule.level`.
 
```typescript
    @boc.Deleting({
        constr: RVDossierLot,
        level: 1
    })
    private static async SecondRule(target: RVDossierLot, msg: boc.Message) {
        // Rule 1
    }
    
    @boc.Deleting({
        constr: RVDossierLot,
        level: 2
    })
    private static async FirstRule(target: RVDossierLot, msg: boc.Message) {
        // Rule 2
    }

```
[Back to Boc](./Boc)