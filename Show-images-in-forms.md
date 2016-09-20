To manage images in forms, we have two possibilities :

# Image url
In this case, we manipulate reference of image.

## Form
``` javascript
{
	"$bind": "photo", 
	"$widget": "imageurl"
}
```

## Data
``` javascript
var data = { firstName: "John", lastName: "Doe", photo: "./camus.jpg" };
```

You can see demo for more informations...

# Image
In this case, we manipulate stream of image, in base64 format.

## Form
``` javascript
{
	"$bind": "photo"
}
```
## Schema
``` javascript
"properties": {
	"photo": { "title": "Photo", "type": "string", "format": "stream" }
},
```