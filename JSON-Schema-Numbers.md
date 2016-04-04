**Integer**

Integer
```javascript
"Count": {
    "title": "Count",
    "type": "integer",
    "format": "int32" //default value
}
```

**Double** (A double-precision 64-bit)
```javascript		
"Montant": {
    "title": "Montant",
    "type": "number",
    "format": "double" //default value for type = number 
}
```

**Float** (A single-precision 32-bit)
```javascript
"Montant": {
    "title": "Montant",
    "type": "number",
    "format": "float"
}
```


Integer 64 bits
```javascript
"Count": {
    "title": "Count",
    "type": "string",
    "format": "int64" 
}
```


**Money**
```json		
"Montant": {
    "title": "Montant",
    "type": "number",
    "format": "money"
}
```

**Quantity**
```json
"Quantity": {
    "title": "Quantity",
    "type": "number",
    "symbol": "kg",
    "decimals": 2,
    "maximum": 100000,
    "minimum" : 0,
    "exclusiveMaximum": true,
    "exclusiveMinimum": true
}
```

[Back to JSON Schema](./JSON-Schema)