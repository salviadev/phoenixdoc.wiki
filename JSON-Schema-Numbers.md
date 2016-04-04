**Integer**

Integer
```javascript
"Count": {
    "title": "Count",
    "type": "integer",
    "format": "int32" //default value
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
    "type": "number", // string?
    "divideBy": 0.01, //divideBy or decimals or scale
    "decimals": 2, //divideBy or decimals or scale
    "scale": 2, //divideBy or decimals or scale
    "format": "decimal" 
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