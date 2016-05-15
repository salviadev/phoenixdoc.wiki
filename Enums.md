### Embedded enums

```javascript
{
  "$properties": {
      "status": {
          "$type" : "string",
          "enum" : ["ok", "error", "warning"],
          "enumNames" : ["Ok", "Error", "Warning"]
      } 
  }  
}
```

### Loading enums using an EnumManager

```javascript
{
  "$properties": {
      "status": {
          "$type" : "string",
          "$enumref" : "Status.codif" 
      } 
  }  
}
```





[Back to UX Home](./UX)