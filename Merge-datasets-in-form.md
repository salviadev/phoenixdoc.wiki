[Demo](http://salviadev.github.io/demos/merge_datasets.html)

``` javascript
"datasets": {
	"main": {
		"$main": true,
		"$type": "basic",
		"$output": {
			"ds1": "$context.ds1",
			"ds2": "$context.ds2"
		}
	},
	"ds1": {
		"$type": "basic",
		"$data": [
			{
				"code": "nom",
				"libelle": "DUPONT"
			},
			{
				"code": "prenom",
				"libelle": "Jean"
			},
			{
				"code": "age",
				"libelle": "24"
			}
		],
		"$output": '$data'
	},
	"ds2": {
		"$type": "basic",
		"$data": {
			"app": "Phénix"
		}
	}
}
```

_**Pour rappel** : la sortie d'un dataset de type "basic" est définie dans "$output"._
_Par défaut, cette valeur est "$data"._

Après ceci, nous pourrons avoir accès aux deux datasets "ds1" et "ds2" dans le **form** et dans le **controller**.

[Back to Change log](./Change log)