## Manipulation des objets 

```typescript
// Création d'une facture
const facture = await c.createNew<Facture>(Facture);

// Création d'une facture avec initialisation des propriétés 
const facture = await c.createNew<Facture>(Facture, null, null, false, {
   code: 'FF25885',
   libelle: 'Abonnement à prélèvement mensuel',
});

// Chargement d'une facture depuis la base des données
const facture = await c.getOne<Facture>(Facture, { code: '0000001' });

// Chargement des plusieurs factures depuis la base des données 
const factures = await c.getMany<Facture>(Facture, { code: {$in: ['0000001', '0000002'] });

// Recherche d'un objet (model / view) dans la mémoire  
const parentView = c.getOneInMem<DossierFinEncView>(DossierFinEncView, { id: target.parentEncViewId });

// Recherche d'un objet (model / view) en mémoire  par référence
const aideVente = c.getInMemByRef<RVAideVente>(aideVenteRef);

// Obtenir la référence d'un objet
const aideVenteRef = aideVente.$reference;

// Marquer un objet comme supprimé   
await facture.toDelete();  
```

## Manipulation des relations 

Relations `one-to-one` (référence)

```typescript
const facture = await c.createNew<Facture>(Facture);
const tiers = await c.getOne<Tiers>(Tiers, { code: 'ING' }); 

// Ajouter un tiers à la facture  
await facture.set_tiers(tiers);

// Enlever le tiers de la facture 
await facture.set_tiers(null);

// Obtenir le tiers de la facture 
const tiersFacture = await facture.tiers();
```

Relations `one-to-many` (liste)

```typescript
const facture = await c.createNew<Facture>(Facture);
const ligne = await c.createNew<FactureDetail>(FactureDetail);

// Ajouter d'une ligne à la facture  
await facture.details.link(ligne);

// Suppression d'une ligne de la facture 
await facture.details.unlink(ligne);
await ligne.toDelete();

// Obtenir la liste des détails d'une facture
const details = await facture.details.toArray();
```

## Manipulation des données (SQL)

```typescript
// Chargement des plusieurs factures depuis la base des données 
const facturesInfo = await c.getDataObjects<{code: string, libelle: string}>(Facture, {
  select: ['code', 'libelle'],
  filter: { code: {$in: ['0000001', '0000002'] },
});
const map = new Map<string, string>();
for (const item of facturesInfo) {
   map.set(item.code, item.libelle) 
}
```
Plus des exemples [GetData Method](./GetData-Method)


[Back to Formation](./Formation)