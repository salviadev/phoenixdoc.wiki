* [Les paquets développes par Salvia](#les-paquets-développes-par-salvia)
* [Semantic Versioning](#semantic-versioning)
* [Dépendances dans package.json](#dépendances-dans-packagejson)
* [Publication d’une nouvelle version d’un paquet](#publication-dune-nouvelle-version-dun-paquet)


### Les paquets développes par Salvia
Les paquets développes par Salvia sont des paquets privés, nous n’allons pas les publier dans le registre npm, mais dans notre registre ([verdaccio](http://verdaccio)). Pour les paquets privés il faut les nommer en utilisant les règles npm [package.json](./https://docs.npmjs.com/files/package.json#name), [private-modules](https://docs.npmjs.com/private-modules/intro#setting-up-your-package).

Nous avons choisi `@phoenix` comme scope.

### Semantic Versioning
Les versions des paquets node utilisent la numérotation  « Semantic Versioning » :

En bref :

Étant donné un numéro de version MAJEUR.MINEUR.CORRECTIF, il faut incrémenter :

* Le numéro de version MAJEUR quand il y a des changements non rétro compatibles,
* Le numéro de version MINEUR quand il y a des ajouts de fonctionnalités rétro compatibles,
* Le numéro de version de CORRECTIF quand il y a des corrections d’anomalies rétro compatibles

Des libellés supplémentaires peuvent être ajoutés pour les versions de pré-livraison et pour des métadonnées de construction sous forme d’extension du format MAJEURE.MINEURE.CORRECTIF.

### Dépendances dans package.json
Comment gérer les dépendances dans package.json :
[https://docs.npmjs.com/getting-started/semantic-versioning](https://docs.npmjs.com/getting-started/semantic-versioning)
[https://semver.npmjs.com](https://semver.npmjs.com/) (voir en bas de page how do i...)


### Publication d’une nouvelle version d’un paquet.

* Quand un paquet est prêt à être publié suite à une correction ou amélioration il faut déterminer la partie du numéro version (MAJEUR.MINEUR.CORRECTIF) qui est à incrémenter.
* S’assurer que le registre du yarn est bien [http://verdaccio](http://verdaccio) par la commande :
    - `yarn config get registry` 
* Si non configurer le registre du yarn:  
    - `yarn config set registry http://verdaccio`
* S’assurer que toutes les modifications sont « commited » dans git
*  Publier la nouvelle version avec
    - `yarn publish`
    - Il faut changer le n° de version en fonction des modifications. Yarn change automatiquement le n° de version dans package.json et il va ajouter un tag vX.Y.Z dans git
* Il faut pousser les modifications et le tag (2 push)
* Il faut appeler yarn upgrade dans les autres paquets pour bénéficier de la nouvelle version


[Back to Boc](./Boc)