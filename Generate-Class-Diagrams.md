[PlantUML](http://plantuml.com) is a popular diagramming tool that uses simple textual descriptions to draw UML diagrams.

## Prerequisites

Install [Graphviz](http://www.graphviz.org/) to be able to generate images diagram

## Define diagrams 

In the folders `AccessionRV/schema/Models/Accession/diagrams`, `AccessionRV/schema/Models/SpoDirect/diagrams` or `AccessionRV/schema/Views/Accession/diagrams` edit file `diagrams.json`.

Run `npm run entity`  or `npm run view`.

You can see the class diagrams in the folder `AccessionRV/diagrams`.

## Example

File `AccessionRV/schema/Views/diagrams/diagrams.json` 

```json
{
  "GPView": {
    "classes": [
      "GPBaseView"
     ],
     "options": {
       "onlyRelations": true
     }
   }
}
```

Result: `AccessionRV/diagrams/GPView.png` :

![](https://raw.github.com/salviadev/phoenixdoc/master/images/diagrams/GPView.png)


[Back to Boc](./Boc)