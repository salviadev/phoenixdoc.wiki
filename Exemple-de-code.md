## Manipulation des objets 

```typescript
// Chargement d'une facture depuis la base des données
const facture = await c.getOne<Facture>(Facture, { code: '0000001' });

// Chargement des plusieurs factures depuis la base des données 
const factures = await c.getMany<Facture>(Facture, { code: {$in: ['0000001', '0000002'] });

// Recherche d'un objet (model / view) dans la mémoire  
const parentView = c.getOneInMem<DossierFinEncView>(DossierFinEncView, { id: target.parentEncViewId });

// Recherche d'un objet (model / view) en mémoire  par référence
const aideVente = c.getInMemByRef<RVAideVente>(aideVenteRef);

// Obtenir la référence d'un objet
const aideVenteRef = aideVenteRef.$reference 

// Marquer un objet comme supprimé   
await facture.toDelete();  
```

## Manipulation des relations 

[Back to Formation](./Formation)