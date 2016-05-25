## Adding a form in a page

### Create ther Meta (schema) for the Form 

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


### Add the form into a page


[Back to UX Home](./UX)
