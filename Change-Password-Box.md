![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/Password.png)

Schema 
```json
{
	"type": "object",
	"properties": {
		"oldPassword": { "title": "Old Password", "type": "string", "format": "password", "capabilities": { "noConfirming": true } },
		"password": { "title": "New Password", "type": "string", "format": "password" }
	},
	"states": {
		"oldPassword": { "isMandatory": true },
		"password": { "isMandatory": true }
	}

}
```
Form

```json
{
	"name": "form",
	"$type": "block",
	"$items": [
		{
			"$bind": "oldPassword"
		},
		{
			"$bind": "password"
		},
		{
			"$bind": "$$password"
		}
	]
}     
```

[Back to UX Home](./UX)