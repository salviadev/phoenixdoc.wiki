## Adding a form in a page

### Create the Meta (schema) for the Form 

In the folder `src/{module}/ui/forms/meta` add a json file by example `user.json` : 

```json
{
    "type": "object",
    "properties": {
        "lastName": {
            "type": "string",
            "title": "Last Name"
        },
        "firstName": {
            "type": "string",
            "title": "First Name"
        },
        "fullName": {
            "type": "string",
            "title": "First Name"
        }

    }
}

```

 
### Create the Form 


In the folder `src/{module}/ui/forms` add a json file by example `user.json` : 


```json
{
    "name": "user",
    "form": "true",
    "$type": "block",
    "$items": [
        { "$bind": "firstName" },
        { "$bind": "lastName" },
        { "$bind": "fullName" }
    ]
}
```

### Code source 

In the folder `src/{module}/widgets` add a typesctipt file file by example `user.ts` : 

```typescript
/// <reference path="../../../public/libs/phoenix-cli/dist/phoenix.d.ts" />
/// <reference path="../../../public/libs/phoenix-cli/typings/browser.d.ts" />
namespace Phoenix {
    export module myModume {
        let  _customData = customData;
        
        class UserFormController extends ui.FormController {
            private updateFullName(model) {
                let fn = [];
                if (model.firstName) fn.push(model.firstName);
                if (model.lastName) fn.push(model.lastName.toUpperCase());
                model.lastName = fn.join(' ');
            }
            //called on firstName changed
            onFirstName(action, model, form) {
                this.updateFullName(model);
            }
            //called on lastName changed
            onLastName(action, model, form) {
                this.updateFullName(model);
            }
            onModelChanged(action, model, form) {
                super.onModelChanged(action, model, form);
                switch(action.property) {
                    //....
                }
            }
            initObjectState(model: any) {
                this.updateFullName(model);
            }
        };
        _customData.register('myapp.mymodule.user.controller', new UserFormController());
    }
}

```

### Adding the form into a page




[Back to UX Home](./UX)
