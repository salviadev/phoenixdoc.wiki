[Demo](http://salviadev.github.io/demos/forms/form-data.html)

To store any data in a form add the entry 'data' in the layout of the form.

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

[Back to UX Home](./UX)