## AccessionRV

### Mettre à jour les dépendances externes dans le répertoire `node_modules`   

`yarn`

### Régénération des classes persistantes, à appeler chaque fois quand on modifie un fichier dans le répertoire `./AccessionRV/schema/Models`

`yarn entity`

### Régénération des classes des views, à appeler chaque fois quand on modifie un fichier dans le répertoire `./AccessionRV/schema/Views`

`yarn view`

### Synchronisation de la base des donnés paramétré dans `./AccessionRV/config.js`. A exécuter après la modification d'un ficher de `./AccessionRV/schema/Models` et la compilation

`yarn update-database`

### Compilation complète (Toujours à faire avant un `git push`)

`gulp` 

### Compilation incrémentale

`gulp ic` 

### Démarrer le serveur  
`node .`
 
## AccessionUX 

### Mettre à jour les dépendances externes dans le répertoire `node_modules`   

`yarn`

### Mettre à jour les dépendances externes dans le répertoire `public`. A faire après  `yarn`.  

`grunt -install-client`

### Compilation

`grunt`

### Démarrer le serveur de développement  
`node .`


[Back to Formation](./Formation)