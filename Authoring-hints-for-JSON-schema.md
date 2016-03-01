At design time, use `$widget` and  `$widgetOptions` to control the type of widget for a field.  

Example:

 
```json
"properties": {
   "browser": {
      "type": "string",
      "title": "Browser",
      "enum": ["Firefox", "Chrome", "Opera", "Edge"],
      "$widget": "radio",
      "$widgetOptions": { "horizontal": true}
    }
}

```

[Back to Authoring](./Form-Authoring)