![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/enumlist.png)


Schema :

```json
{
	"properties": {
		"usedBrowsers": {
			"title": "Browsers",
			"type": "array",
			"items": {
				"type": "string",
				"enum": ["moz", "chrome", "safari", "ie", "opera"],
				"enumNames": ["Firefox", "Google Chrome", "Safari", "Internet Explorer", "Opera"]
			}
		}
	}
} 
``` 

Data:

```json
{
    "name": "form",
    "$items": [
        {
            "$type": "block",
            "$items": [
                { "$items": [{ "$bind": "usedBrowsers", "$widget": "enums-list" }] }
            ]
        }
    ],
    "$type": "block"
}
```

Layout :

```json
{
    "usedBrowsers": ["moz", "chrome", "safari", "ie"]
}
```


[Back to UX Home](./UX)