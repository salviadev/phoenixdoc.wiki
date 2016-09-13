

Open modal form: 

```javascript

//Open modal form
ui.showModalForm({
    name: 'user', // form name 
    meta: 'user', // meta name
    controller: 'fp1.user.controller', // controller
    options: { "title": "Users", "buttons": [{ "pattern": "validate" }] } // modal title && buttons
})
```

Controller: 

```javascript

class UserModalFormController extends _ui.FormController {
    onValidate(action, model, form, modal) {
        model.$save().then(function (data) {
            form.broadcast('event-refresh', null);
        }).catch(function (ex) {
        });
    }
    onEventRefresh(action, model, form, modal) {
        modal.close();
    }
    onModelChanged(action, model, form, modal) {
        super.onModelChanged(action, model, form, modal);
   }
};
_customData.register('fp1.user-modal.controller', new UserModalFormController());
```

[Back to UX Home](./UX)