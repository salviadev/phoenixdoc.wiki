![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/Password-field.png)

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
      "$bind": "password"
    },
    {
      "$bind": "$$password"
    }
  ]
}
```

``$$password`` is a hidden  field used to confirm password.


[Back to UX Home](./UX)