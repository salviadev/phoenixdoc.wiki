Type = String

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/enum-filtered-1.png)

Type = Number

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/enum-filtered-2.png)

```javascript
$(function () {
	var layout = {
		"name": "form",
		"$items": [{
			"$type": "block",
			"$items": [
				{ "$items": [{ "$bind": "type" }] },
				{ "$items": [{ "$bind": "operator" }] }
			]
		}
		],
		"$type": "block"
	};
	var schema = {
		"properties": {
			"type": {
				"title": "Field Type",
				"type": "string",
				"enum": ["string", "number"],
				"enumNames": ["String", "Number"]
			},
			"operator": {
				"title": "Operator",
				"type": "string",
				"enum": ["eq", "neq", "contains", "startWith"],
				"enumNames": ["Equal", "Not Equal", "Contains",  "Start With"],
				"filters": {
					"string": ["eq", "neq", "contains", "startWith"],
					"number": ["eq", "neq"]
				}
				
			}

		}
	};
	var data = {};

	(function om() {
		Phoenix.ui.OpenForm(
			$('#form'), layout, schema, data, {},
			function (action, data) {
				switch (action.property) {
					case "type":
						data.$states.operator.filter = data.type;	
						break;
				}
			});
	})();

});
```

[Back to UX Home](./UX)