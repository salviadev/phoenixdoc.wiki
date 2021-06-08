* [Compilez et lancer AccessionUX](#compilez-et-lancer-accessionux)
* [Créez l'écran de modification / création d'un article](#créez-lécran-de-modification--création-dun-article) 
* [Modifiez les json de page/schema/form](#modifiez-les-json-de-pageschemaform)  

### Compilez et lancer AccessionUX

`grunt`

`node .`

### Créez l'écran de modification / création d'un article

Dans Chrome ouvrez: 
`http://localhost:9999/accession/debug.html#!/home-page`

![](https://raw.github.com/salviadev/phoenixdoc/master/images/learning/create-article-detail.png)

### Modifiez les json de page/schema/form

[Back to Formation](./Formation)
* Dans le menu ajoutez une entrée pour ouvrir l'écran d'article
`/AccessionUX/src/accession/ui/menus/detail-left.json`

```json
{
  "$title": "Orders",
  "$items": [
    {
      "$title": "Création d'un article",
      "$link": {
        "$page": "orders/articles/article-detail"
      }
    }
  ]
}
```
