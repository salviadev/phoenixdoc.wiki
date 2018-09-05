To activate inline editing for a grid set property `editing` true.
To disable the editing mode for a column,  you can set `editing` false for the column.

```json
{
    "$bind": "Offres",
    "$widget": "basicgrid",
    "options": {
        "editing": true,
        "columns": [
            { "$bind": "code", "options": {  "editing": "false" } },
            { "$bind": "Type", "options": { "width": 120 } }
        ]
    }
}
```

[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-inline-editing?$inline=true)

[Back to Grid](./Grid)