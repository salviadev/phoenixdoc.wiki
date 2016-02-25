![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/Memo-field.png)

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