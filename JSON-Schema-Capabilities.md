
Indexes by example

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
            "capabilities": "sortable" 
        },
        "lastName": { "type": "string" },
        "age": { "type": "number", "decimals": 0 },
    }
}
```

[Back to JSON Schema](./JSON-Schema)