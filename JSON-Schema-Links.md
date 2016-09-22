## Meta :
``` javascript
{
    "primaryKey": "id",
    "properties": {},
    "links": {
        "save": {
            "title": "Enregistrer"
        }
    }
}
```

## Form:
``` javascript
{
	"$bind": "$links.save",
	"options": {
		"type": "success",
		"button": true,
		"width": "8em",
		"right": true,
		"inline": true
	}
}
```

As you can see, you can parameter a few options :
- "type" : bootstrap class of button component (already personalized in phenix framework)
- "button" : true or false
- "width" : width of button component

## Controller:
Today, we have two ways to catch action :
- onModelChanged
``` javascript
onModelChanged(action, model, form) {
    let that = this;
    super.onModelChanged(action, model, form);
    switch (action.property) {
        case "$links.save":
            model.$save().then(function(){
                window.history.back();
            });
        break;
    }
}
```
- on[NameOfLink]
``` javascript
onSave(action, model, form) {
    model.$save().then(function(){
        window.history.back();
    });
}
```

[Back to JSON Schema](./JSON-Schema)