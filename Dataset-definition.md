Each module can have one or more datasets: 


```javascript
"datasets": {
   "data1": { "$type": "odata" /*.. */},
   "data2": { "$type": "odata" /*.. */}
}
```

Example of dataset: 


```javascript
"data1": {
    "$type": "basic/odata/...",  /* type of dataset */
    "$method": "GET",
    "$data": null, /* default data*/
     // list of events that triggers  execution of dataset
    "$triggers": ["$load", "user-op-changed"], 
    "$condition": "$url.create", /* dataset is executed only if $condition is true */ 
    "$params": { }, /* input params binding for dataset */ 
    "$output": { }, /* output binding */,
    "$transform": { }, /* custom output binding */,
    "$beforeExecute": "customParams", /* allow to change dataset $params before execute*/ 
    "$default": true, /* default dataset */,
    "$autoselect": {"idop": "$mem.idop"}, /* find the item with idop="$mem.idop" and select it */, 
    "$emit": {...}, /* emit this event when an item is selected or the dataset is loaded*/ 
    "link": "path_ds", // link vers un dataset externe défini dans le répertoire datasets (link: "sous_rep/sous_rep/ds").
}

```
### ``$type``
Supported datasets: 
* "basic" used for memory data
* "odata" odata service 
* "rest" Rest service 
* "menu" menu service (returns a json description of menu) 

### ``$params``

#### ``$params`` for basic 
For a "basic" dataset,  ``$params`` is always  null or undefined

#### ``$params`` for Odata
 
Example  for "odata" datasets: 

```javascript
"$params": {
    "$module": "AnalyseOffre",
    "$entity": "SPO_MARCHE", /* "$entity": {"type":"string" "value": "SPO_MARCHE"} */
    /* "$entityId": {} */ 
    "$top": 4,               /* "$top": { "type":"int" "value": 4} */
    "$skip": 5,
    "$search": {"field": "commune", "type": "string"},
    "$filter": {
        "$left" : 'idop',
        "$op" : "eq",
        "$right" : {"type": "string", value:"$url.idop"}
    }
}
```
* ``$filter`` - Odata filter 

Operator ``in``: 

```json
{
    "$op": "in",
    "$left": "id",
    "$children": [
         { "type": "string", "value": "1" },
         { "type": "string", "value": "2" }
    ]
}
```




* ``$search`` Search settings for some (mgdis) odata providers. Otherwise we use params.$search

```javascript
// search on single field
"$search": {"field": "commune", "type": "string"}
// search on multiple fields
"$search": [{"field": "commune", "type": "string"}, {"field": "lbcommune", "type": "string"}]
```

* ``$url`` URI search part
In the above example we use $url.idop to refer  the search part of url.(for /xxx?idop=1000   $url.idop = 1000)

#### ``$params`` for rest 

```javascript
"$params": {
    "$url": "/api/rest/users"
    "$query" { 
        "userId": "{"type": "string", value:"$url.user"}",
        "details" : 1
     },
    "$list": "list" //obsolete don't use it, use $output = {documents: "$data.list"}
}

//GET  /api/rest/users?userId=toto&details=1
```

```javascript
"$params": {
    "$url": "/api/rest/user({{$url.id}})"
}

//GET  /api/rest/user(1)
```



### ``$output``

Describes how  the result of dataset execution is mapped to output.

Let's assume that result is: 
```javascript
{
   "name": "John"
}
```
No mapping: 

```javascript
"$output": null

// Output: 
{"name": "John"}

```


Custom mapping: 

```javascript
"$output": {
   "nom": "$data.name" // $data is result of dataset execution
}

// Output: 
{"nom": "John"}

```

### ``$beforeExecute``

Use a javascript function to change dataset $params before execute.


``"$beforeExecute": "checkOneOperation"``

```javascript
 
  var mt = function (params) {
     let ctx = _link.context();
     if (ctx.$url.idop) {
        params.$filter =  {"$left" : 'idop', "$op" : "eq", "$right" : {"type": "string", value:"$url.idop"};
    } 
     }
     return params;
  }
  _customData.register("datasets.transform.checkOneOperation", mt );
```

### ``$transform``

Use a javascript function to map dataset result to output.

Let's assume that result is: 
```javascript
{
   "name": "John"
}
```

Custom mapping: 

```javascript
 var customTransform = function (data) {
    return {nom: data.name};
 }
 Phoenix.customData.register("datasets.transform.MyTransform",customTransform );

"$transform": "MyTransform"

// Output: 
{"nom": "John"}

```

### ``$emit`` &&  ``$updateMem`` &&   ``$updateLocal``
For ``odata`` datasets when en resource is selected or loaded, dataset can emit an event or can update a global/local variable.

Example: 

```javascript
//simple
"$emit": "item-selected" // when an item is selected dataset emits "item-selected"

//complex
"$emit": {
     // when items are loaded dataset emits "all-items-loaded"
    "$loaded": { 
          $name: "all-items-loaded"
    },
    // when an item is selected dataset emits "item-selected"
    "$changed": {
           "$name": "item-selected",
           "$updateMem": { /*... */ },
           "$updateLocal": { /*... */ }
     }
}
```
"$updateMem": {},  //update a global memory variable ($mem) when item is selected 
"$updateMem": {},  //update a module local variable ($local)  when item is selected 

Example: 

```javascript
"$updateMem": {
   "code": "$item.code", // $item is the selected item
   "title": "$item.tile"
}

"$updateLocal": {
   "code": "$item.code", // $item is the selected item
   "title": "$item.tile"
}

```


[Back to UX Home](./UX)