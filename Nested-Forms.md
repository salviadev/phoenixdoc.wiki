A nested form is a form that is inserted in another form. You can think  the subform as a reusable view.


Examples of using the subforms
* [Embedding a form as a layout](Nested-Forms#embedding-a-form-as-a-layout)  
* [Embedding a form in a control](Nested-Forms#embedding-a-form-in-a-control)  
 
### Embedding a form as a layout

Use **`$ref`** and **`$refProperty`**  to link to a nested form.

```javascript
{
  // using "address-form" subform to show property "billAddress"
  "$ref": "address-form",  
  "$refProperty": "billAddress",
  "$refController": "my.registered.controller"   // default undefined
}
```

### Embedding a form in a control

Using a subform to modify a line:

```javascript
{
  "$bind": "typologie",
  "$widget": "basicgrid",
  "options": {
    "columns": [/* */], 
    "layouts": {
      "edit": "edit-typo" //form used to modify a line 
      
    },
    "rows": {
      "detail": {
        "layout": "edit"
      }
    }
  }
}
```

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/nested/authring-grid-detail.png)

[Back to UX Home](./UX)