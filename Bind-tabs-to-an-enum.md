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

Form layout:

```json
```

[Back to UX Home](./UX)