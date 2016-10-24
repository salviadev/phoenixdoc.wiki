# Extensions odata
## Paramètre `$filter`
Ajout des nouvels opérateurs

 - Opérateur `in`
```
$filter=browser in ('chrome', 'ie', 'firefox')
$filter=type in (12, 20, 18)
```

```
GET {hostname}/data/mdr/{namespace}/odata/Users?$filter=nom in ('DURANT','KAMARA')
// Récupérer les utilisateurs dont le nom est soit DURANT ou soit KAMARA
```

[Back to MDR](./MDR)