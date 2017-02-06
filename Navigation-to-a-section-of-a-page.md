# Navigation dans une page

Il est possible de naviguer entre sections dans une page à l’aide d’un menu de navigation. Concrètement, la page se scroll pour rendre visible la section. En plus, il est possible de naviguer directement vers une section depuis une autre page en mettant dans le querystring de la page `$scroll={ancre}` : 
```javascript
{hostname}/{module}/index.html#/{page}?$scroll=three
```
[Demo](http://salviadev.github.io/demos/menu-scroll.html)

Exemple de form avec section (name d'un conteneur de type block ou row définit une section : link-ancre)
```javascript
{
        "name": "form",
        "$type": "block",
        "$items": [
          {
                 "$type": "block",
                 "$name": "one", // Section => ancre
                 "$title": {
                      "value": "One"
                 },
                 "$items": []
           },
           {
                 "$type": "block",
                 "$name": "two", // Section => ancre
                 "$title": {
                      "value": "Two"
                 },
                 "$items": []
            },
            ...
         ]
}

```

[Demo](http://salviadev.github.io/demos/menu-scroll.html)



[Back to UX Home](./UX)


