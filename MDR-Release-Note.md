## 2017-09-11
* 634 : [aggregate=$distinct] (./Aggregations)
* FIX 635 : GET sur .../odata/<entity>/$count renvoi une erreur 500 <entity>.id n'existe pas

## 2017-09-06
* 613 : [GET many permet de spécifier $format=csv;gzip (csv gziped) ou gzip (json gziped)](./mdr-support-odata-query-$format)
* 616 : [API administration des namespace (permet de créer dynamiquement des namespaces)](./https://github.com/salviadev/phoenixdoc/wiki/mdr-installation-parametrage)
* FIX 625 : casse non respecté dans le $metadata pour base PostgreSQL
* FIX 618 : dans le mode multitenant isolated ordre création des entités non respecté

## 2017-07-26
* 615 : [relation automatique d'une sous-entité vers le parent avec le nom 'parentObject'](./mdr-utilisation-schema-create)
* 611 : [support type natif json de PostgreSQL](./mdr-utilisation-schema-create)
* 588 : [support contrainte FK dans SGBD pour une relation](./mdr-utilisation-schema-create)
* 548 : [support $levels dans $expand](./mdr-support-odata-query-$expand)
* FIX 614 : requête $count=true sur un namespace multiTenant=none ne valorise pas odata.count dans la réponse
* FIX 617 : base Postgres renvoie les noms de propriété tout en minuscule
* FIX 622 : filtre id IN + $expand renvoie une erreur 500 nom 'id' ambigü

## 2017-06-08
* FIX 612: BATCH UPDATE sur plusieurs instances d'une entité ne met à jour qu'une seule

## 2017-05-15
* FIX 610 : $entities(id) fonctionne pour DELETE mais pas pour GET
* 566 : [support If-Match concurrency check dans le header de PUT et PATCH (hors JSON-patch)](./mdr-numéros-automatiques)
* 578 : [$filter ou $select sur sous-entité est possible sans spécifier $expand](./mdr-support-odata-query-$filter)

## 2017-05-10
* 583 : [possibilité d'appliquer un leftJoin sur une chaine de relations (leftJoin=rel1/rel2/rel3/...)](.//mdr-extensions-odata)
* 580 : [support de wildcard dans opérateur Contains (comme un SQL LIKE)](./mdr-support-odata-query-$filter)
* 576 : possibilité d'insérer des données inter-tenant (identifié par tenantId=0) dans une entité multitenant
* FIX 599 : BATCH ne supporte pas un add sur une entité
* FIX : BATCH ne supporte pas un remove sur une entité

## 2017-05-02
* 582 : [support $expand imbriqué](./mdr-support-odata-query-$expand)
* 586 : [support Prefer autoExpand sur GET many](./mdr-numéros-automatiques)
* 587 : [Prefer autoExpand est maintenant récursif](./mdr-numéros-automatiques)
* 596 : [le tenanId est obligatoire ; BATCH vérifie maintenant que le paramètre est bien présent dans la requête](./mdr-support-json-patch-historisation)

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
* 252 [support du batch au format json-patch (POST {baseUrl}/odata/json-patch-batch)](./mdr-support-json-patch-historisation)

## 2017-03-29
* FIX : 581 PUT d'une entité avec sous-entité provoque une erreur 500 conversion date
* FIX : 584 suppression d'une vue ne supprime pas dans la base
* FIX : 585 update d'une vue ne recréé pas la vue dans la base
* [251 - suppport PATCH de type "application/json-patch+json"](./mdr-support-json-patch-historisation)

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
* [support syntaxe odata {sous-entite}/{prop} dans $filter et $select de l'entité principale](./mdr-support-odata-query-$filter)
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