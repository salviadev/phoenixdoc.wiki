**Integer**

Integer
```javascript
"Count": {
    "title": "Count",
    "type": "integer",
    "format": "int32" //default value
}
```
Integer (32 bits)
```javascript
"Count": {
    "title": "Count",
    "type": "integer"
}
```

Integer (16 bits)
```javascript
"Count": {
    "title": "Count",
    "format": "int16" 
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
```javascript	
"Montant": {
    "title": "Montant",
    "type": "number",
    "format": "money" //use lang settings
}
```

**Decimals**
```javascript	
"Rate": {
    "title": "Rate",
    "type": "number",
    "decimals": 2, //divideBy or decimals or scale
    "precision": 18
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