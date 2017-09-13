## 2017-04-18
* [Ajout des nouvelles fonctionnalités](./MDR) avec des parties comme :
     * [Json patch, historisation et traitement batch](./mdr-support-json-patch-historisation)
## 2017-04-06
* FIX 585 : création de VIEW injecte le champ id ce qui n'est pas souhaitable
* FIX 591 : JSON-PATCH suppression enfant supprime en fait le parent
* FIX 590 : JSON-PATCH dtm absent dans réponse
* FIX 592 : réponse json-patch format date-time incorrect

## 2017-04-04
* FIX 589 un PATCH au fomat json-patch fait planter le serveur
* 252 support du batch au format json-patch (POST {baseUrl}/odata/json-patch-batch)

## 2017-03-29
* FIX : 581 PUT d'une entité avec sous-entité provoque une erreur 500 conversion date
* FIX : 584 suppression d'une vue ne supprime pas dans la base
* FIX : 585 update d'une vue ne recréé pas la vue dans la base
* 251 - suppport PATCH de type "application/json-patch+json"

## 2017-03-14
* FIX : GET avec $expand renvoi un mauvais format de date-time pour les propriétés de type date-time (#579)

## 2017-03-13
* FIX : PATCH, PUT d'une entité avec sous-entité provoque une erreur 500 suite renommage parent id (#577)

## 2017-03-03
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

## 2017-02-01
* [Ajout des nouvelles fonctionnalités](./MDR) avec des parties comme :
     * leftJoin et innerJoin ([Extentions odata](./mdr-extensions-odata)),
     * Stockage les blobs sur disque ([blobStorage](./mdr-installation-parametrage)),
     * json patch
     * multiTenant en mode isolated
     * Possibilités de stocker les référentiels des entités sur msql, mongodb ou postgresql

## 2016-10-28
* [Création de la documentation du MDR](./MDR) avec des parties comme :
     * Introduction,
     * Installation et paramétrage,
     * Utilisation,
     * Support odata,
     * Extensions odata,
     * Erreurs,
     * Documentations.




[Back to MDR](./MDR)