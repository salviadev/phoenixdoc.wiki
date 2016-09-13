[Demo](http://salviadev.github.io/demos/forms/form-data.html)

To store any data in a form add the property `data` in the layout of the form.

Example: 
```javascript
{
    "name": "user",
    "form": "true",
    "data": {
        "datasets": {},
        "defaultUser": {
            "firstName": "John",
            "lastName": "Doe"
        }			
    },
    "$type": "block",
    "$items": [
        { "$bind": "firstName" },
        { "$bind": "lastName" },
        { "$bind": "fullName" }
    ]
}

```

Access form's data from controller: 

```javascript
class UserFormController extends _ui.FormController {
    onLoadDefault(action, model, form) {
        model.firstName = form.formData.defaultUser.firstName;
        model.lastName = form.formData.defaultUser.lastName;
    }
};

```

 



[Back to UX Home](./UX)