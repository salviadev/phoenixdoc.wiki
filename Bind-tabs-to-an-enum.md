## Controlling visibility of tabs using an enumerated

Schema:
```json
{
    "type": "object",
    "properties": {
        "activeTab": {
            "type": "string",
            "title": "Change Active Tab",
            "enum": ["one", "two", "three"],
            "enumNames": ["One", "Two", "Three"]
        }
    }
}
```
To control the visibility of an accordion pages, we use `$bindPages` to bind and `$name` to identify the pages.
 
Form layout:

```json
{
    "$type": "block",
    "$items": [
        {
            "$type": "block",
            "$items": []
        },
        {
            "$type": "accordion",
            "$widget": "none",
            "$bindPages": "activeTab",
            "$items": [
                {
                    "opened": true,
                    "$name": "one",
                    "$title": {
                        "value": "Fire"
                    },
                    "$type": "accordion-group",
                    "$items": [
                        {
                            "$type": "html",
                            "$html": "<h2>One</h2><p>This is tab One</p>"
                        }
                    ]
                },
                {
                    "$type": "accordion-group",
                    "$name": "two",
                    "$title": {
                        "value": "Two"
                    },
                    "$items": [
                        {
                            "$type": "html",
                            "$html": "<h2>Two</h2><p>This is tab Two</p>"
                        }
                    ]
                },
                {
                    "$type": "accordion-group",
                    "$name": "three",
                    "$title": {
                        "value": "Three"
                    },
                    "$items": [
                        {
                            "$type": "html",
                            "$html": "<h2>Three</h2><p>This is tab Three</p>"
                        }
                    ]
                }
            ]
        },
        {
            "$type": "block",
            "$inline": true,
            "$items": [{ "$bind": "activeTab", "$widget": "grpbtn" }]
        },

    ],
    "form": true
}

```

[Demo](http://salviadev.github.io/demos/binded-tabs.html)

[Back to UX Home](./UX)