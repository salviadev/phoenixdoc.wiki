
## How Forms works

Json Schema + Layout + Data  -> [PhoenixJs Framework]  -> Form  

### [JSON Schema] (./JSON-Schema) 

Example: 
```json
{
    "type": "object",
    "properties": {
        "lastName": {
            "type": "string",
            "title": "Last Name"
        },
        "firstName": {
            "type": "string",
            "title": "First Name"
        }
    }
}
```

### Data
```json
{
    "firstName": "John",
    "lastName": "Doe"
}
```
### Layout

```json
{
    "name": "customer",
    "$type": "block",
    "$items": [
        { "$bind": "firstName" },
        { "$bind": "lastName" }
    ]
}
```
### Form  

[Back to Home](./)