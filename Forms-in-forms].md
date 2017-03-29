Open a form in a form: 

```javascript

//Open modal form
parentForm.openInlineForm({
    where: 'detail', // open child form  here (layout name)
    name: 'user',    // form name 
    meta: 'user',    // meta name
    controller: 'fp1.user.controller', 
    data: { firstName: 'John', lastName: 'Doe' }
})
```


[Back to UX Home](./UX)