* [Configuration](./MDR-Configuration)
* [Entities management](./Entities-management)



## Entities management

### Create a json schema:    
`curl  -H "Content-Type: application/json" --data @SpoCommune.json -X POST "http://localhost:7000/sms/odata/$entities"`

### Update  a json schema: 
`curl  -H "Content-Type: application/json" --data @SpoCommune.json -X PUT "http://localhost:7000/sms/odata/$entities('SpoCommune')"`

### Remove  a json schema:
`curl -X DELETE  "http://localhost:7000/sms/odata/$entities('SpoCommune')"`
 
## Import Data

Mode insert: 

`curl -v -F file=@SpoCommune.json -X POST "http://localhost:7000/sms/api/upload/SpoCommune?truncate=true&tenantId=1`

Mode insert/update: 

`curl -v -F file=@SpoCommune.json -X POST "http://localhost:7000/sms/api/upload/SpoCommune?tenantId=1`

## Upload binary property
`curl -v -F file=@john.smith.jpg -X POST "http://localhost:7000/data/sms/odata/SPO_IMAGES(img='john.smith.jpg')/photo?tenantId=1"`




[Back to MDR](./MDR)