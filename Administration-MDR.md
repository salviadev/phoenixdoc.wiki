## Configuration

Todo:  structure of config.json file

## Entities management
curl -v -F file=@SpoCommune.json -X POST "http://localhost:7000/sms/upload/SpoCommune?truncate=true&tenantId=1

* Create a json schema:    
`curl  -H "Content-Type: application/json" --data @SpoCommune.json -X POST "http://localhost:7000/sms/odata/$entities"`

* Update  a json schema
`curl  -H "Content-Type: application/json" --data @SpoCommune.json -X PUT "http://localhost:7000/sms/odata/$entities('SpoCommune')"`

* Remove  a json schema
`curl -X DELETE  "http://localhost:7000/sms/odata/$entities('SpoCommune')"`
 