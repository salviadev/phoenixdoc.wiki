
### Primary Key on multiple fields

```json
{
        "type": "object",
        "primaryKey": "firstName,lastName",
        "properties": {
            "firstName": { "type": "string" },
            "lastName": { "type": "string" },
            "age": { "type": "number", "decimls": 0 },
        }
}
```

[Back to JSON Schema](./JSON-Schema)