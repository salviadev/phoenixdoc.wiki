

* `sortable` - the field is sortable
* `searchable`  - the field is searchable
* `filtrable`  - the field is filtrable



```json
    "type": "object",
    "primaryKey": "id",
    "indexes": [
        { "fields": "firstName asc, lastName asc", "unique": true },
        { "fields": "age desc", "unique": false }
    ],
    "properties": {
        "id": { "type": "string" },
        "firstName": { 
            "type": "string",
            "capabilities": "sortable,filtrable,searchable" 
        },
        "lastName": { "type": "string" },
        "age": { "type": "number", "decimals": 0 },
    }
}
```

[Back to JSON Schema](./JSON-Schema)