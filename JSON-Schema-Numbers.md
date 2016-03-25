**Integer**

Number without decimals
```json		
"Count": {
    "title": "Count",
    "type": "number",
    "decimals": 0
}
```

Integer
```json	
"Count": {
    "title": "Count",
    "type": "integer"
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