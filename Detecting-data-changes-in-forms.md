In the case of  SyncForms, the model  has the property `containerHasChanges`  which indicates that there are changes and the save action is enable.

### Save/Apply action

To manage the enable/disable state of the button 'save' you must mark in the schema which action is the action save. To do that you have to add `"isSave" : true`

```json
{
  "links": {
    "save": {
      "title": "Appliquer",
      "isSave": true
    }
  }
}

```

### Display a warning message when trying to navigate to another page


Normally, to navigate to another page in the controller you have  something like that:  

```javascript
_link.execLink({ $page: 'ponderation'}, {}, { operation: 'stade' });

```
To have a confirmation message when there are changes you must add `$checkForChanges` and `$form`.

```javascript
_link.execLink({ $page: 'ponderation', $checkForChanges: true, $form: form}, {}, { operation: 'stade' });

```


[Back to UX Home](./UX)



