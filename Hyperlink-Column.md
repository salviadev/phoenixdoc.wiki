A hyperlink column allows you to display hyperlinks in the Grid.

* [Grid Options](#grid-options)
* [Schema](#schema)

## Grid Options


*  `linesAsColumns` - The property that contains column's definition  

Form: 

```json
{
  "$bind": "Offres",
  "$widget": "basicgrid",
  "options": {
    "columns": [
      {
        "$bind": "title",
        "options": {
          "$link": {
             "action": "detail"
          }
       }
      }
    ]
  }
}
```

Schema: 

Declare link `detail` in schema:

```json
{
  "type": "object",
  "properties": {
    "Offres": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/Item"
      },
      "links": {
        "detail": {
          "ux": true
      }
}
```

## Demo
[Demo](https://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-column-link?$inline=true)

[Back to Grid](./Grid)