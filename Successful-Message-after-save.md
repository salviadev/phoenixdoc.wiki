To display a successful message after executing an action you must add the  `successMessage` property in schema.

```json
{
  "links": {
    "save": {
      "title": "Appliquer",
      "successMessage": true
    }
  }
}
```

The successful dialog box has a title and a message.To customize the title of the box you can change the schema title or specify the title and the message:

```json
{
  "links": {
    "save": {
      "title": "Appliquer",
      "successMessage": { 
         "title": "Funny message",
         "content": "You are lucky."
      }
    }
  }
}
```


[Back to UX Home](./UX)
