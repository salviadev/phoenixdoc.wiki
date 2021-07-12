Important

* [ObjectInit](#objectinit)
* [BeforeSave](#beforesave)
* [Deleting](#deleting)
* [RoleChange](#rolechange)
* RoleChanging
* ModelChange
* PropChange
* PropChanging

Autres
* ObjectChanging
* BeforeGetData
* AllSaved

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
const article = c.createNew<Article>(Article);
// Chargement d'un article depuis la base des données: déclenche la règle init 
const article = c.getOne<Article>(Article, { code: 'CAR' });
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
const article1 = c.createNew<Article>(Article);
// Chargement d'un article depuis la base des données
const article2 = c.getOne<Article>(Article, { code: 'CAR' });
// Chargement d'un article depuis la base des données
const article3 = c.getOne<Article>(Article, { code: 'ENGINE' });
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

Déclencheurs: 

```typescript
// Chargement d'un article depuis la base des données
const article2 = c.getOne<Article>(Article, { code: 'CAR' });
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

Déclencheurs: 

```typescript
// Chargement d'une facture depuis la base des données
const facture = c.getOne<Article>(Facture, { code: '0000001' });
// Création d'une ligne de détail 
const montant = await c.createNew<FactureDetail>(FactureDetail);
// Ajout d'une ligne 
awiat facture.details.link(montant); // la règle addRemoveDetails est déclenché: boc.MessageType.Link
// Suppression d'une ligne 
awiat facture.details.unlink(montant); // la règle addRemoveDetails est déclenché: boc.MessageType.UnLink
```

[Back to Formation](./Formation)