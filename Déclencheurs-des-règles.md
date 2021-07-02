Important

* [ObjectInit](#objectinit)
* BeforeSave
* Deleting
* RoleChange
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
  // Création d'un article
  const article = c.createNew<Article>(Article);
  // Chargement d'un article depuis la base des données
  const article = c.getOne<Article>(Article, { code: 'CAR' });
```




[Back to Formation](./Formation)