## Aggregations `aggregate`, `groupby`, `having`

Structure table Operations:
 
`http://localhost:7000/sms/odata/SpoOperation?tenantId=1&$select=lib,commune,dtDebut,fpParLogt`

```json
{"value":[
{"lib":"Les Hauts du Plessis","commune":"SAINT NICOLAS","fpParLogt":54343.09},
{"lib":"Résidence Plein Soleil","commune":"BORDEAUX","dtDebut":"2010-02-01T00:00:00.000Z","fpParLogt":11623.92},
{"lib":"Résidence Concordia II","commune":"BREMEIL","dtDebut":"2010-05-01T00:00:00.000Z","fpParLogt":36133.18},
{"lib":"Concordia III","commune":"BREMEIL","dtDebut":"2010-05-01T00:00:00.000Z","fpParLogt":36133.18}
]}

```