Open a form in a form: 

```javascript

//Open form
parentForm.openInlineForm({
    where: 'detail', // open child form here (layout name)
    name: 'user',    // form name 
    meta: 'user',    // meta name
    controller: 'fp1.user.controller', 
    data: { firstName: 'John', lastName: 'Doe' }
})
```

[Demo](http://salviadev.github.io/demos/detail-form.html)

[Back to UX Home](./UX)