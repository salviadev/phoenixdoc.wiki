### Definition

```typescript
exists(
  constr: ModelObjectConstructor<ModelObject> | string, 
  filter: any, storeName?: string
): Promise<boolean>;
```

### Example: before remove a "procedure" we have to check if the "procedure" is already used by other objects 

```typescript
public static async removeProcedure(target: SpoProcedure) {
  const c = target.container;
  let exists = await c.exists(SpoProgramme, { idproced: target.idproced }, DataDriverNames.SpoDirect);
  if (exists) {
    throw new boc.BOErr(c.t('Il y a des programmes qui utilisent cette procédure.'));
  }

  exists = await c.exists(SpoTypeOuvrage, { codeproctc: target.idproced }, DataDriverNames.SpoDirect);
  if (exists) {
    throw new boc.BOErr(c.t('Il y a des types ouvrage qui utilisent cette procédure.'));
  }
  exists = await c.exists(SpoTrancheTravaux, { idproced: target.idproced }, DataDriverNames.SpoDirect);
  if (exists) {
    throw new boc.BOErr(c.t('Il y a des tranches travaux qui utilisent cette procédure.'));
  }
  exists = await c.exists(SpoComporteUnN02, { idproced: target.idproced }, DataDriverNames.SpoDirect);
  if (exists) {
    throw new boc.BOErr(c.t('Il y a des opérations qui utilisent cette procédure.'));
  }
  exists = await c.exists(SpoNatureTravaux, { codeprocedure: target.idproced }, DataDriverNames.SpoDirect);
  if (exists) {
    throw new boc.BOErr(c.t('Il y a des natures travaux qui utilisent cette procédure.'));
  }
  // Remove actions conditionnelles
  c.storeCommands.addBeforeUpdate(SpoActionsConditionnellesPIN02, {
    operation: 'delete',
    filter: { iddom: 'DOMOPE', idproced: target.idproced },
  });
  // Remove acteurs sur actions de la procedure
  c.storeCommands.addBeforeUpdate(SpoInEMETPI, {
    operation: 'delete',
    filter: { iddom: 'DOMOPE', idproced: target.idproced },
  });
  // Remove procedure actions
  c.storeCommands.addBeforeUpdate(SpoInCPEtapeI, {
    operation: 'delete',
    filter: { iddom: 'DOMOPE', idproced: target.idproced },
  });
  // Remove procedure etapes
  c.storeCommands.addBeforeUpdate(SpoInEtapePI, {
    operation: 'delete',
    filter: { iddom: 'DOMOPE', idproced: target.idproced },
  });
  // Remove gantt de la procedure
  c.storeCommands.addBeforeUpdate(SpoGantt, {
    operation: 'delete',
    filter: { refProced: target.idproced },
  });
  await target.toDelete();
}
```

Model

![](https://raw.github.com/salviadev/phoenixdoc/master/images/boc/accession/procedure.svg)

[Back to Boc](./Boc)
