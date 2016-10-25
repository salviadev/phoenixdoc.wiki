# Extensions odata

## Paramètre `$filter`
***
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

* [aggregate](./mdr-support-odata-query-aggregate)
* [groupby](./mdr-support-odata-query-groupby)
* [having](./mdr-support-odata-query-having)

[Back to MDR](./MDR)