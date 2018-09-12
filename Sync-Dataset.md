A "Sync form" allow to syncronize the model client-side with the model server-side. Every user action is sent using json-patch protocol to the server.

Declaring a sync dataset in a form: 
```json
{
  "datasets": {
    "lots": {
      "$type": "sync",
      "$params": {
         "$entity": "GrillePrix",
         "$data": {
            "tranche": "$url.tranche",
            "operation": "$url.operation"
         }
      }
    }
  }
} 

```

* `$type` must be `sync`
* `$entity` is the name of the server side view 
* `$data` is used create views with parameters




[Back to UX Home](./UX)
