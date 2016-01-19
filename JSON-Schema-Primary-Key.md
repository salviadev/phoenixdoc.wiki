
Primary Key on multiple fields

```json
{
        "type": "object",
        "primaryKey": "firstName,lastName",
        "properties": {
            "firstName": { "type": "string" },
            "lastName": { "type": "string" },
            "age": { "type": "number", "decimals": 0 },
        }
}
```

Primary Key on single field

```json
{
        "type": "object",
        "primaryKey": "commentId",
        "properties": {
            "commentId": { "type": "string" },
            "comment": { "type": "string" },
        }
}
```
[Back to JSON Schema](./JSON-Schema)