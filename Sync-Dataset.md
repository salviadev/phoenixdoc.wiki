A "Sync form" allow to syncronize the model client-side with the model server-side. Every user action is sent using json-patch protocol to the server.

Declaring a sync dataset in a form: 
```json
{
  "datasets": {
    "lots": {
      "name": "initLots",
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



[Back to UX Home](./UX)
