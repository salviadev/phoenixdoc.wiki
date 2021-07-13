Important

* [ObjectInit](#objectinit)
* [BeforeSave](#beforesave)
* [Deleting](#deleting)
* [RoleChange](#rolechange)
* [RoleChanging](#rolechanging)
* [ModelChanged](#modelchanged)
* [PropChange](#propchange)
* [PropChanging](#propchanging)

Autres
* [ObjectChanging](#objectchanging)
* [BeforeGetData](#beforegetdata)
* [AllSaved](#allsaved)

## ObjectInit
Cet événement est déclenché quand un objet model ou un view est instancié. 


Exemple: 
```typescript
@boc.ObjectInit({
    constr: Article,
})
private static async init(target: Article, msg: boc.Message) {
    if (target.objectState === boc.ObjectState.New) {
        if (!target.data.code) {
            target.data.code = 'A' + Utils.formatId(target.id, 8);
        }
        target.data.prix = target.data.prix || 0;
    }
}
```

Déclencheurs: 

```typescript
// Création d'un article: déclenche la règle init   
const article = await c.createNew<Article>(Article);
// Chargement d'un article depuis la base des données: déclenche la règle init 
const article = await c.getOne<Article>(Article, { code: 'CAR' });
```

## BeforeSave

Cet événement est déclenché quand sur on appelle la méthode `save` de container pour les instances des models modifiées. 


Exemple: 
```typescript
@boc.BeforeSave({
    constr: Article,
})
private static async beforeSave(target: Article, msg: boc.Message) {
    // Si l'objet est supprimé on sort
    if (targe.isDeleted) {
        return;
    }
    // Validation d'objet
    this.validateArticle(target);
    // Propagations ...
}
```

Déclencheurs: 

```typescript
// Création d'un article
const article1 = await c.createNew<Article>(Article);
// Chargement d'un article depuis la base des données
const article2 = await c.getOne<Article>(Article, { code: 'CAR' });
// Chargement d'un article depuis la base des données
const article3 = await c.getOne<Article>(Article, { code: 'ENGINE' });
await article3.set_libelle('Engine');
await c.save();
```
Sur `c.save()` la règle `beforeSave` est appelé pour `article1` (nouveau) et `article3`(modifié). La règle n'est pas appelé pour `article2` parce que il n'est pas modifié.

## Deleting

Cet événement est déclenché quand sur on appelle la méthode `toDelete` d'une instance d'un model. 

Exemple: 
```typescript
@boc.Deleting({
    constr: Article,
})
private static async beforeRemove(target: Article, msg: boc.Message) {
   const c = target.container;
   // verifier si l'article peut être supprimé
    try {
        await Utils.checkCanRemoveObject(target, []);
    } catch (e) {
        throw new boc.BOErr(c.t('L\'article est utilisé.'));
    }
    // ....
}
```

Déclencheurs: 

```typescript
// Chargement d'un article depuis la base des données
const article2 = await c.getOne<Article>(Article, { code: 'CAR' });
await article2.toDelete();
```

La méthode `toDelete` déclenche la règle `beforeRemove`.

## RoleChange
Cet événement est déclenché quand un rôle de type référence  ou liste change.

Exemple: 
```typescript
@boc.RoleChange({
    constr: Facture,
    propName: 'details',
})
private static async addRemoveDetails(target: Facture, msg: boc.Message) {
   const c = target.container;
   const item = c.getInMemByRef(msg.data.opposite) as FactureDetail;
   if (msg.kind === boc.MessageType.Link) {
     // item vient d'être ajouté 
   } if (msg.kind === boc.MessageType.UnLink) {
     // item vient d'être supprimé 
   }
}
```

Déclencheurs: 

```typescript
// Chargement d'une facture depuis la base des données
const facture = await c.getOne<Facture>(Facture, { code: '0000001' });
// Création d'une ligne de détail 
const montant = await c.createNew<FactureDetail>(FactureDetail);
// Ajout d'une ligne 
awiat facture.details.link(montant); // la règle addRemoveDetails est déclenché: boc.MessageType.Link
// Suppression d'une ligne 
awiat facture.details.unlink(montant); // la règle addRemoveDetails est déclenché: boc.MessageType.UnLink
```
## RoleChanging
Cet événement est déclenché quand un rôle de type référence ou liste change. Il permet de empêcher la modification de rôle.

Exemple: 
```typescript
@boc.RoleChanging({
    constr: Facture,
    propName: 'details',
})
private static async beforeAddRemoveDetails(target: Facture, msg: boc.Message) {
   const c = target.container;
  if (msg.data.roleChange === 'link') {
     const item = c.getInMemByRef<FactureDetail>(msg.data.oppositeRef) as FactureDetail;
     const items = await target.details.toArray();
     if (items.length >= 10) {
       msg.data.accept = false;
       msg.data.reason = c.t('Une facture peut avoir maximum 10 lignes.');
     }
  }
}
```

Déclencheurs: 

```typescript
// Création d'une facture
const facture = await c.createNew<Facture>(Facture);
for (let i = 0; i < 100; i++) {
  // Création d'une ligne de détail 
  const montant = await c.createNew<FactureDetail>(FactureDetail);
  // Ajout d'une ligne 
  awiat facture.details.link(montant); // la règle beforeAddRemoveDetails est déclenché
}
const items = awiat facture.details.toArray();
console.log(items.length); // 10
```
## ModelChanged
Cet événement est déclenché quand le model d'un view change.

Exemple: 
```typescript
@boc.ModelChanged({
  constr: FactureDetailView,
})
private static async modelChanged(target: FactureDetailView, msg: boc.Message) {
  const tiers = target.model ? await target.model.tiers() : null;
  target.mappings.fromModel = true;
  await target.set_codeTiers(tiers?.code);
  await target.set_libTiers(tiers?.libelle);
}
```

Déclencheurs: 

```typescript
// Chargement d'une facture depuis la base des données
const facture = await c.getOne<Facture>(Facture, { code: '0000001' });

// Création d'un view 
const view = await c.createNew<FactureDetailView>(FactureDetailView);
await view.set_model(facture); // la règle modelChanged est déclenché

```

## PropChange
Cet événement est déclenché quand une propriété d'un view ou model change.

Exemple: 
```typescript
@boc.PropChange({
  constr: Tiers,
  propName: ['firstName', 'lastName'], 
})
private static async calculateFullName(target: Tiers, msg: boc.Message) {
  const list: string[] = [];
  if (target.firstName) list.push(target.firstName); 
  if (target.lastName) list.push(target.lastName.toUpperCase());
  await target.set_fullName(list.join(' '));
}
```

Déclencheurs: 

```typescript
// Création d'un tiers
const tiers = await c.createNew<Tiers>(Tiers);
await tiers.set_firstName('John'); // la règle calculateFullName est déclenché
console.log(tiers.fullName); // John
await tiers.set_lastName('Doe'); // la règle calculateFullName est déclenché
console.log(tiers.fullName); // John DOE

```

## PropChanging
Cet événement est déclenché quand une propriété d'un view ou model change. Il permet de empêcher la modification de la propriété  ou la correction de la valeur. 

Exemple: 
```typescript
 @boc.PropChanging({
   constr: Article,
   propName: 'prix'
})
private static async beforePrixChanged(target: Article, msg: boc.Message) {
  msg.data.accept = true;
  msg.data.newValue = Math.max(msg.data.newValue, 0);
}
```

Déclencheurs: 

```typescript
// Chargement d'un article depuis la base des données
const article = await c.getOne<Article>(Article, { code: 'CAR' });
await article.set_prix(-1000); // la règle beforePrixChanged est déclenché
console.log(tiers.prix); // 0
```

## ObjectChanging
Cet événement est déclenché on essaye de modifier un model. On peut empêcher la modification de model.

Exemple: 
```typescript
@boc.ObjectChanging({
  constr: Article,
})
private static async lockBeforeEditing(target: Article, msg: boc.Message) {
  await target.lock();
  msg.data.accept = true;
}
```

Déclencheurs: 

```typescript
// Chargement d'un article depuis la base des données
const article = await c.getOne<Article>(Article, { code: 'CAR' });
// modification d'article
await article.set_prix(1000); // la règle lockBeforeEditing est déclenché
await article.set_prix(2000); // la règle lockBeforeEditing n'est déclenché (l'article est déja modifié)
```

## BeforeGetData
Cet événement est déclenché quand le framework boc sérialise un view vers un client (écran / api)

Exemple: 
```typescript
@boc.BeforeGetData({
  constr: FactureDetailView,
  isGlobal: true,
})
private static async beforeGetData(target: FactureDetailView, msg: boc.Message) {
  if (target.totalIsDirty) {
     await target.set_totalIsDirty(false);
     const lignes = await target.model.details.toArray();
     const total = await target.total();
     let mnt = 0;
     for (const item of lignes) {
        mnt = mnt + item.montant;
     }
     await total.set_montant(mnt);
  }
}
```

## AllSaved
Cet événement est déclenché après la sauvegarde d'un model dans la base des données

Exemple: 
```typescript
@boc.AllSaved()
private static async updateTrancheCumuls(objects: boc.ModelObject[], msg: boc.Message) {
  for (const o of objects) {
    if (o.classInfo.constr === RVTrancheCommerciale) {
      const tranche = o as RVTrancheCommerciale;
      await tranche.updateCumuls();
    }
  }
}
```

Déclencheurs: 

```typescript
// Chargement d'une tranche depuis la base des données
const tranche= await c.getOne<RVTrancheCommerciale>(RVTrancheCommerciale, { code: 'TC00000058' });
// modification de la tranche
await tranche.set_existeGP(true);
await c.save(); // la règle updateTrancheCumuls est déclenché 
```
[Back to Formation](./Formation)