
To show a field as a textarea you have to specify in schema `type: "string"` and `format: "text"` or `format: "json"`.    
 

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/Text-field.png)

Schema:

```json
{
    "type": "object",
    "properties": {
        "options": {
            "title": "Options",
            "type": "string",
            "format": "json"
        }
    }
}
```


Form:

```json
{
  "type": "block",
  "$items": [
    {
      "$bind": "options",
      "$options": {"rows" : 5 }
    }
  ]
}
```


[Back to UX Home](./UX)