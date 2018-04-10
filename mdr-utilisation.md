# Utilisation

Pour utiliser le MDR, il faut d'abord définir les schémas d'entités manipulés, connaitre le namespace utilisé, uploader les schémas définis et uploader le données correspondants aux entités sur le MDR. Ensuite, on pourra interroger et mettre à jour les schémas et/ou les données.

* [Définir un schéma d'entité](./mdr-utilisation-schema-create)
* [Définir un schéma de vue](./mdr-utilisation-schema-vue)
* [Upload et mise à jour de schémas](./mdr-utilisation-schema-upload)
* [Upload de données](./mdr-utilisation-data-upload)
* [Visualisation de schéma ou données](./mdr-utilisation-visu)
* [Traitement batch](./mdr-utilisation-batch)
* [Données publiques inter-tenants](./mdr-utilisation-public)
* [Autres](./Mdr-autres)
* [Options](./mdr-utilisation-headers)






**{hostname}/data/mdr/{namespace}/odata/...** : Racine pour inter-agir avec un MDR

```
http://localhost:7000/data/mdr/banque/odata/Users
```


[Back to MDR](./MDR)