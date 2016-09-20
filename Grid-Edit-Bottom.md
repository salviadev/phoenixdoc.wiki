[Demo](http://salviadev.github.io/demos/grid-detail-bottom-edit.html)

## Delete line :

```javascript
case "Offres.$item.$links.remove":
	data.Offres.remove(action.actionParams);
	break;
```

## Select line by default :
In data, set : $select to true...

```javascript
var data = {
	OAT: true, 
	Name: "EEEE",
	Offres: [
		{ Libelle: "Offre BP", Type: "oat", Date: "2001-05-11", VAT: 400.253, caracTA: { Price: 300.77, $states: { Price: { decimals: 0 } } } },
		{ $select: true, Libelle: "Offre CL", Type: "swap", Date: "2001-05-11", VAT: 33, Selected: true, caracTA: { Price: 102.5, $states: { Price: { isHidden: true, decimals: 2 } } } },
		{ Libelle: "Offre CE", Type: "oat", Date: "2016-05-11", VAT: 45.22, $states: {Type: {isDisabled: true}}, caracTA: { Price: 525.55, $states: { Price: { isReadOnly: true, decimals: 3 } } } }
	]
};
```

## States by line
See example above.