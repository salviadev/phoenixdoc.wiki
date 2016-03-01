Json Schema + Layout + Data  -> [PhoenixJs Framework]  -> Form  

### [JSON Schema] (./JSON-Schema) 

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

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/forms/simple.png)

[Back to Home](./)