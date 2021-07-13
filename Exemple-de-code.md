## Manipulation des objets 

```typescript
// Chargement d'une facture depuis la base des données
const facture = await c.getOne<Facture>(Facture, { code: '0000001' });

// Chargement des plusieurs factures depuis la base des données 
const factures = await c.getMany<Facture>(Facture, { code: {$in: ['0000001', '0000002'] });
```

[Back to Formation](./Formation)