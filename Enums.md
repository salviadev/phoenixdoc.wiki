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

### Enums using a relation

Values of enums are loaded from data.

Schema: 

```javascript
{
  "$properties": {
      "status": {
          "$type" : "string",
          "enum": {
		"arrayProperty": "datasets.statusValues",
		"code": "code",
		"title": "libelle"
	  }
      } 
  }  
}
```
Data: 
```javascript
{
  "datasets": {
      "statusValues": [
          { "code": "ok", "libelle": "OK"},
          { "code": "error", "libelle": "eRROR"}
      ] 
  }
  // ...  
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

Register an Odata Enum Manager:

```javascript
namespace Phoenix {
  export module fp1{
    var
      _data = data,
      _su = Observable.SchemaUtils;
    var em = new _data.OdataEnumManager('fp1', 'Fp1Codif', "categorie", 'code', 'lib', 'ordre');
    _su.registerEnumManager('codif', em);
  }
}
 
```

The 'codif' enum manager will  load enum and enumNames : 
 
`GET /fp1/odata/Fp1Codif?$filter=categorie eq 'Status'&$orderby=categorie,ordre`






[Back to UX Home](./UX)