## Aggregations by example

Structure:
 
`http://localhost:7000/sms/odata/SpoOperation?tenantId=1&$select=lib,commune,dtDebut,fpParLogt`

```json
{"value":[
{"lib":"Les Hauts du Plessis","commune":"SAINT NICOLAS","fpParLogt":54343.09},
{"lib":"Résidence Plein Soleil","commune":"BORDEAUX","dtDebut":"2010-02-01","fpParLogt":11623.92},
{"lib":"Résidence Concordia II","commune":"BREMEIL","dtDebut":"2010-05-01","fpParLogt":36133.18},
{"lib":"Concordia III","commune":"BREMEIL","dtDebut":"2010-05-01","fpParLogt":36133.18}
]}
```
### `aggregate`

```
select count(*) as count from SpoOperation
http://localhost:7000/sms/odata/SpoOperation?tenantId=1&aggregate=$count() as count

select distinct lib as Information  from SpoOperation
http://localhost:7000/sms/odata/SpoOperation?tenantId=1&aggregate=$distinct lib as Information 
```
```json
{"value":[{"count":4}]}
```

### `groupby`
```
select count(*) as count, commune from SpoOperation groupby commune
http://localhost:7000/sms/odata/SpoOperation?tenantId=1&aggregate=$count() as count&groupby=commune
```
```json
{"value":[
  {"count":1,"commune":"BORDEAUX"},
  {"count":2,"commune":"BREMEIL"},
  {"count":1,"commune":"SAINT NICOLAS"}
]}
```

### `having`

```
select sum(fpParLogt) as fpParCommune, commune from SpoOperation groupby commune having fpParCommune > 120000
http://localhost:7000/sms/odata/SpoOperation?tenantId=1&aggregate=$sum(fpParLogt) as fpParCommune&groupby=commune&having=fpParCommune gt 12000
```
```json
{"value":[
  {"fpParCommune":54343.09,"commune":"SAINT NICOLAS"},
  {"fpParCommune":72266.36,"commune":"BREMEIL"}
]}
```

[Back to MDR](./MDR)