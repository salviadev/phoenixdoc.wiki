A hyperlink column allows you to display hyperlinks in the Grid.

* [Grid Options](#grid-options)
* [Schema](#schema)
* [Controller](#controller)

## Grid Options


Declare the column `title` as HyperLink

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

## Schema 

Declare the action `detail` in the schema:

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
  } 
}
```

## Controller

Execute some code on click: 

```typescript

namespace Ergo {
    const _p = Phoenix,
        _customData = _p.customData;
    class GridWithLink extends Phoenix.ui.FormController {
        public onModelChanged(action, model, form) {
            switch (action.property) {
                case 'Offres.$links.detail':
                    const item = action.actionParams;
                    form.navigate('demos/grid-selecting', {
                        canGoBack: true,
                        checkForChanges: false,
                        urlSearch: {
                            code: item.title
                        }
                    });
                    break;
                
            }

        }
    }
    _customData.register('demos.grid-link.controller', new GridWithLink());
}
```

## Demo
[Demo](https://salviadev.github.io/ergo/ergo/index.html#!/demos/grid-column-link?$inline=true)

[Back to Grid](./Grid)