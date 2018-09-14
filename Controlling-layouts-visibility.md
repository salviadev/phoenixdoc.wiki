* [Controling visibility of a layout using the state isHidden](#controling-visibility-of-a-layout-using-the-state-ishidden)
* [Controling visibility of a layout using the value of a property](#controling-visibility-of-a-layout-using-the-value-of-a-property)

## Controling visibility of a layout using the state `isHidden`

You can control the visibility of a layout via  `$bindState`.

Example:

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/visibility.png)


Layout: 
```json
{
    "name": "form",
    "$type": "block",
    "$items": [
        {
            "$type": "html",
            "$bindState": "content",
            "$html": "<div><h2>Content</h2>Anim pariatur cliche reprehenderit, enim eiusmod high life accusamus terry richardson ad squid. 3 wolf moon officia aute, non cupidatat skateboard dolor brunch. Food truck quinoa nesciunt laborum eiusmod. Brunch 3 wolf moon tempor, sunt aliqua put a bird on it squid single-origin coffee nulla assumenda shoreditch et. Nihil anim keffiyeh helvetica, craft beer labore wes anderson cred nesciunt sapiente ea proident. Ad vegan excepteur butcher vice lomo. Leggings occaecat craft beer farm-to-table, raw denim aesthetic synth nesciunt you probably haven't heard of them accusamus labore sustainable VHS.</div>",
            "$items": [

            ]
        },
        {
            "$type": "block",
            "$inline": true,
            "$items": [
                {
                    "$bind": "$links.toggleContentVisible"
                }
            ]
        }
    ]
}
```

Schema: 
```json
{
    "type": "object",
    "properties": {
        "content": {
            "type": "string"
        }

    },
    "links": {
        "toggleContentVisible": { "title": "Toggle Content visibility" }
    }

}
```

Toggle Content visibility:

```javascript
  data.$states.content.isHidden = !data.$states.content.isHidden;
```

## Controling visibility of a layout using the value of a property

You can control the visibility of a layout via  `bindVisibility` and  `bindVisibilityValue`.
When the value of property refered by `bindVisibility` is equal with `bindVisibilityValue` the block is visible.

Example:

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/layouts/visibility.png)


Layout: 
```json
{
    "name": "form",
    "$type": "block",
    "$items": [
        {
            "$type": "html",
            "bindVisibility": "showContent",
            "bindVisibilityValue": false,
            "$html": "<div><h2>Content</h2>Anim pariatur cliche reprehenderit, enim eiusmod high life accusamus terry richardson ad squid. 3 wolf moon officia aute, non cupidatat skateboard dolor brunch. Food truck quinoa nesciunt laborum eiusmod. Brunch 3 wolf moon tempor, sunt aliqua put a bird on it squid single-origin coffee nulla assumenda shoreditch et. Nihil anim keffiyeh helvetica, craft beer labore wes anderson cred nesciunt sapiente ea proident. Ad vegan excepteur butcher vice lomo. Leggings occaecat craft beer farm-to-table, raw denim aesthetic synth nesciunt you probably haven't heard of them accusamus labore sustainable VHS.</div>",
            "$items": [

            ]
        },
        {
            "$type": "block",
            "$inline": true,
            "$items": [
                {
                    "$bind": "$links.toggleContentVisible"
                }
            ]
        }
    ]
}
```

Schema: 
```json
{
    "type": "object",
    "properties": {
        "showContent": {
            "type": "boolean"
        }

    },
    "links": {
        "toggleContentVisible": { "title": "Toggle Content visibility" }
    }

}
```

Toggle Content visibility:

```javascript
  data.showContent = !data.showContent;
```



[Back to UX Home](./UX)