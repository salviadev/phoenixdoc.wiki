In the case of  SyncForms, the model  has the property `containerHasChanges`  which indicates that there are changes and the save action is enable.

### Save/Apply action

To manage the enable/disable state of the button 'save' you must mark in the schema which action is the action save. To do that you have to add `"isSave" : true`

```json
{
  "links": {
    "save": {
      "isSave": true
    }
  }
}

```

### Display a warning message when trying to navigate to another page


Normally, to navigate to another page in the controller you have  something like that:  

```javascript
  form.navigate('societe/societe', {
    canGoBack: true,
    checkForChanges: true,
    urlSearch: { codeSociete: action.actionParams.code }
  });
```
To have a confirmation message when there are changes you must set `checkForChanges=true` .



[Back to UX Home](./UX)



