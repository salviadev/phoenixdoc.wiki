The model in SyncForm has the `isContainerModified` property which indicates that there are changes and the save action is enable.

### Save/Apply action

To be able to manage the enable/disable state of the button 'save' you have to mark in the schema which action is the action save. To do that you have to add `"isSave" : true`

```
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


To navigate on another page in the controller you have to do something like that:  

```javascript
_link.execLink({ $page: 'ponderation', $replace: false, $isDetail: true }, {}, { operation: 'stade' });

```
To have a confirmation message when there are changes you must add `$checkForChanges` and `$form`.

```javascript
_link.execLink({ $page: 'ponderation', $replace: false, $isDetail: true, $checkForChanges: true, $form: form}, {}, { operation: 'stade' });

```


[Back to UX Home](./UX)



