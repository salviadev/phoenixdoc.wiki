* UML Model

![](https://raw.github.com/salviadev/phoenixdoc/master/images/OneToManyComposition.png)

* JSON Schema

```json
{
	"type": "object",
	"properties": {
		"Lines": {
			"type": "array",
			"items": {
				"type":"object",
				"properties": {
					"id": {
						"type": "string"
					}
				}
			}

		}
	}
}

```

* Data example

```json
{ "Lines": [{"id": "l001"},{"id": "l002"}]}
```

[Back to JSON Schema](./JSON-Schema)