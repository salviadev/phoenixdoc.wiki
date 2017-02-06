# Navigation dans une page

Il est possible de naviguer entre sections dans une page à l’aide d’un menu de navigation. Concrètement, la page se scroll pour rendre visible la section. En plus, il est possible de naviguer directement vers une section depuis une autre page en mettant dans le querystring de la page `$scroll={ancre}` : 
```javascript
{hostname}/{module}/index.html#/{page}?$scroll=three
```

Exemple de form avec section
```javascript
{
        "name": "form",
        "$type": "block",
        "$items": [{
                    "$items": [
                        {
                            "$type": "block",
                            "$name": "one", 
                            "$title": {
                                "value": "One"
                            },
                            "$items": []
                        },
                        {
                            "$type": "block",
                            "$name": "two",
                            "$title": {
                                "value": "Two"
                            },
                            "$items": []
                        },
                        ...
            ]
        }
        ]
    }

```

[Demo](http://salviadev.github.io/demos/menu-scroll.html)



[Back to UX Home](./UX)


