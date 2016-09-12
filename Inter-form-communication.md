If you have a multi-form page you can access another  form via the Form Manager:

```javascript

//form1
onModelToolChange = function(action, model, form) {
    switch (action.property) {
        case "$links.refresh":
            form.broadcast("refresh-event", {from: "form1"});
            break;
    }
}
// Form "test" 
onModelToolChange = function(action, model, form) {
    switch (action.property) {
        case "refresh-event":
            form.$model.$refresh();
            break;
    }
}


```

[Back to UX Home](./UX)