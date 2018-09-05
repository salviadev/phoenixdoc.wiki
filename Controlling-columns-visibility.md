[Demo](http://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-columns-visibility?$inline=true)

To control the visibility of a column based on the value of a property we use `bindVisibility` and `bindVisibilityValue`.

In the following example the column `PriceHT` is visible when `ht === 'ht'` and the column `PriceTTC` is visible when `ht === 'ttc'`
```
{
    "$bind": "Offres",
    "$widget": "basicgrid",
    "options": {
        "columns": [
            {
                "$bind": "PriceHT",
                "options": {
                    "bindVisibility": "ht",
                    "bindVisibilityValue": "ht"
                }
            },
            {
                "$bind": "PriceTTC",
                "options": {
                    "bindVisibility": "ht",
                    "bindVisibilityValue": "ttc"
                }
            }
        ]
    }
}
```
 
[Back to Grid](./Grid)