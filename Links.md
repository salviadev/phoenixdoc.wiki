
Each module can have one or more internal links ( links to pages) : 

```
"links": {
   "link1": {  /*.. */},
   "link2": { /*.. */}
}
```
Example of link: 

```
"operation": {
    "$page": "avancement",  /* link to page avancement */,
    "$module": "obb",  /* link to an another module(application)  */,
    "$pageMobile": "avancement-mobile",  /* link to page avancement (for smartphones) */,
    "$pageTablet": "avancement-tablet",  /* link to page avancement (for tablets) */,
    "$icon": "camera/..." 
    "$search": [ /* search part of location */
         {  
             "left": "idope",
             "right": "datasetop.id" /* use dataset "datasetop"   */
         },
         {  
             "left": "idcommune",
             "right": "$url.idcommune" /* use query field  idcommune  */
         },
     ],  
    "$replace": true  /* Don't add current page in browsing history  */
}
```
### Links on lists 

Example : 
```
"links": {
  "default": {
    "$page": "cities",
    "$search": [
      {
         "left": "city",
         "right": "$item.city"
      }
    ]
  }
}

//generated link: #/cities?city=London
```

### Links in widgets

#### Links by url  

Allow to add a link to a page.       

Example : 

```
<a href="page://communes?replace=true&xxx=typologie.nblogtcoll">Communes</a>
<button data-phoenix-href="page://communes?replace=true&xxx=typologie.nblogtcoll">Communes</button>

```

#### Links by name

You can reference a link defined in module:

Example : 

```
//widget config
"links": {
   "link1": {  /*.. */},
   "link2": { /*.. */}
}

//In html:  

<a href="#" data-phoenix-href="link://link1">Communes</a>
<div data-phoenix-href="link://link1">Communes</div>
```
#### Execute a link in javascript

```
//widget config
"links": {
   "link1": { 
      "$page": "mypage",
      "$search": [/*...*/]
   }
}
```
Call link from Javascript:

```
$scope.module.executeLink("link://link1", {data: "COM", value: 10});

// goto page:  #/mypage?data=COM&value=10

```

[Back to UX Home](./UX)





  