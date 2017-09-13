18 Avril 2017
* [Ajout des nouvelles fonctionnalités](./MDR) avec des parties comme :
     * [Json patch, historisation et traitement batch](./mdr-support-json-patch-historisation)

03 Mars 2017
* [Ajout des nouvelles fonctionnalités](./MDR) avec des parties comme :
     * [Auto-expand par propriété complexe de schema](./mdr-utilisation-schema-create)
     * [Auto-expand par header de requête](./mdr-numéros-automatiques)
     * [filtrer sur une propriété de sous-entité](./mdr-support-odata-query-$filter)
     * Correction de bugs : 
       * $expand avec $select qui supprime le id (554)
       * enlever URL swagger en dur (560)
       * POST d'une entité avec sous-entité (561)
       * Id format int64 (563)
       * clé naturelle sur sous-entité (564)

## 2017-02-07
* support syntaxe odata {sous-entite}/{prop} dans $filter et $select de l'entité principale
* FIX : $select imbriqué dans $expand génère une erreur id non liée

01 Fevrier 2017
* [Ajout des nouvelles fonctionnalités](./MDR) avec des parties comme :
     * leftJoin et innerJoin ([Extentions odata](./mdr-extensions-odata)),
     * Stockage les blobs sur disque ([blobStorage](./mdr-installation-parametrage)),
     * json patch
     * multiTenant en mode isolated
     * Possibilités de stocker les référentiels des entités sur msql, mongodb ou postgresql

28 Octobre 2016
* [Création de la documentation du MDR](./MDR) avec des parties comme :
     * Introduction,
     * Installation et paramétrage,
     * Utilisation,
     * Support odata,
     * Extensions odata,
     * Erreurs,
     * Documentations.




[Back to MDR](./MDR)