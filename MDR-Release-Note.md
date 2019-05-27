## 2019-05-27
* 733 : impacter la taille d'une colonne de type string d'une table en base avec maxLength (varchar (maxLength || 256))
* 732 : chagement de la taille d'une colonne de format `memo` : 4000 à 8000 caractères

## 2019-04-04
* FIX 731 : bug généré par un get avec $top sur requête simple

## 2019-04-02
* FIX 730 : bug généré par un get avec $expand sur une relation réflexive

## 2019-03-07
* FIX 729 : bug généré par un get avec la combinaison de $expand et $orderby

## 2019-02-20
* 728 : prise en compte du tri sur des sous entités ($expand avec $orderby) : $expand=lots($orderby=prixHT desc)
* 727 : prise en compte dans une sélection des propriétés de l'expand implicitement ($select=id&$expand=lots => [{id, lots}])

## 2019-02-01
* FIX 726 : bug généré par un get avec la combinaison de $expand et $count

## 2019-01-09
725 : prise en compte dans la config de la syntaxe { connect: { host: "localhost,8080" } } équivalent à { connect: { host: "localhost", port: 8080 } }
* FIX 724 : bug généré par la mise à jour du schema contenant des propriétés de colonne autre que celles définies (type, format, ...)
* FIX 723 : bug généré par un get avec $count et $orderby contenant au minimun deux colonnes

## 2018-12-06
* FIX 721 : correction de $filtre contenant des apostrophes (apostrophe doublé)
* FIX 720 : corrections sur des dates dans une requête get : decalage de valeur dans une colonne de format date-time et valeur date-time dans une colonne de format date.

## 2018-11-26
* 719 : fusion des modules réalisés pour le mdr avec le mdr : node-utils, mdr-mssql, mdr-postgresql, mdr-mongoDB

## 2018-11-19
* 718 : support des alias dans les selections ($select=id as idDossier, lots/id as idLot) et les jointures (leftJoin=lots as lots2, lots/lotImmo as immo)
* 717 : support de la configuration du mdr dans un fichier js nommé config.js
* FIX 716 : correction du bug relatif au retour d'une colonne simple dans le resultat sous forme de tableau suite à son ajout dans l'aggregate et le groupby à la fois

## 2018-11-07
* 715 : support de doublure dans les jointures en ajoutant des alias (leftJoin=rel1,rel2/rel1 => alias rel1_id, rel2_id, rel1_2_id)
* FIX 714 : correction de bug généré par la duplication de jointure de relation si elle est exprimé plus d'une fois (rel1,rel1/rel2 => rel1 x rel1 x rel2 au lieu de rel1 x rel2)

## 2018-10-17
* FIX 713 : innerJoin avec des relations imbriquées se comporte comme un leftJoin

## 2018-10-02
* FIX 711 : upload de données avec des caractères spéciaux ne persistent pas correctement (caractère remplacé en base)
* FIX 712 : sérialisation de requêtes en upload de données pour corriger le bug de deadlook ou de relations

## 2018-09-20
* FIX 710 : correction d'un bug relatif à l'import de données sur une entité qui a une propriété au format stream

## 2018-09-10
* 709 : ajout de l'opération remove sur une propriété simple en patch ou en batch pour supprimer sa valeur

## 2018-06-28
* FIX 707 : erreur produit sur la mise à jour de schema avec ajout d'une composition : foreignkey sur parentId créé deux fois
* 708 : ne plus rajouté la propriété _nameSpace dans la définition d'entité en bd

## 2018-06-12
* FIX 706 : rendre paramétrable le repertoire de sortie de blob par namespace (blobStorage: { type: "disk", path: "./documents" })
* FIX 705 : parametrer erreur sur récupération d'un blob avec entityId contenant des " ou entityId différent entre upload et download

## 2018-04-18
* FIX 703 : erreur "path n'est pas au bon format" causé par une limite à un niveau de composition sur un patch 

## 2018-04-09
* FIX 668 : erreur sur modification d'une colonne reférencé (type, agrandissement) du schema d'entité
* FIX 702 : rollback de patch contenant des erreurs dans une base sql server (transaction)

## 2018-03-20
* FIX 700 : erreur sur l'upload de schéma dans le cas d'une base isolated

## 2018-03-14
* FIX 699 : dans le service patch ou batch, l'opération add et replace produit le même résultat sur une propriété simple d'un objet
* FIX 698 : on garde une pool de connexion par base de données
* FIX 697 : support de la propriété host et server dans la configuration de connexion d'un namespace

## 2018-03-07
* FIX 696 : Requête avec innerJoin et aggregate ne tient pas compte de l'aggregate

## 2018-03-02
* FIX 695 : erreur sur la récupération de gros volume de données par get many

## 2018-03-01
* FIX 694 : ../odata/Entity/NextId() retourne des valeurs en format string en postgres
* FIX 693 : date affichée est décalée dans le temps du date stockée en base à l'interrogation

## 2018-02-23
* FIX 692 : abscence du tenantId dans les relations dans le cas du multiTenant à shared

## 2018-02-21
* FIX 691 : combinaison de $expand et $top ne retourne pas le résultat attendu

## 2018-01-29
* FIX 686 : warning produit par le service download de base de données causé par une promesse non attendu
* FIX 680 : vues exclues dans le résulat du service download de base de données
* FIX 679 : colonne tenantId renseigné dans un mode tenant isolé

## 2018-01-11
* FIX 687 : données d'une composition imbriquée dans une autre ne sont pas prises dans une importation de données : POST ../api/upload/Entity

## 2017-11-30
* FIX 677 :  Requête get avec $count et $top ne donne pas le bon compte : get ../odata/Entity?$count=true&$top=10

## 2017-11-28
* FIX 669 : Annulation de changement ou de suppression d'entité en cours en cas d'erreur SGBD
* 663 : [Support du téléchargement du contenu d'une source de données sous format json dans un ZIP (MDR/{namespace}/download?expandEntity=true)](./mdr-autres)

## 2017-11-16
* FIX 672 : la requête sql générant une erreur ajoutée dans le message d'erreur
* FIX 671 : POST sur .../odata/json-patch-batch avec une base msql renvoie une erreur 500 avec le message d'érreur de la dernière ligne de la requête sql 

## 2017-11-07
* FIX 662 : $count avec $filter sur une requête impbriquée produit une erreur 500 ($count=true&$filter=fields/code eq 'aa')

## 2017-10-24
* FIX 659 : mise à jour du nom de la fonction lookup du module mime renommé en getType
* FIX 660 : erreur 400 sur l'upload de données binaires avec clé de type string : post .../odata/Image(name='xxxxx')

## 2017-10-18
* FIX 613 : on a complété la fiche 613 : GET many permet de spécifier $format=csv;gzip (csv gziped) ou gzip (json gziped)

## 2017-10-11
* FIX 653 : POST d’une entité avec imbrication et option manualUpdate renvoie erreur 500
* FIX 654 : base système SQL SERVER le MDR plante au démarrage avec erreur sur _dtm

## 2017-10-05
* FIX 650 : comportement différent entre Postgress et MS SQL pour 1 entité no multitenant dans un nampespace isolated
* FIX 649 : suppression des tables ne respecte pas l'ordre chronologique inverse
* FIX 648 : changement type sur colonne Postgres renvoie erreur 500

## 2017-09-22
* FIX 647 : mots clés dans chaine de caractères renvoie erreur 500

## 2017-09-19
* FIX 641 : entités imbriqués à plus de 2 niveaux
* FIX 642 : multiTenant isolated avec Postgres

## 2017-09-11
* 634 : [aggregate=$distinct](./Aggregations)
* FIX 635 : GET sur .../odata/<entity>/$count renvoi une erreur 500 <entity>.id n'existe pas

## 2017-09-06
* 613 : [GET many permet de spécifier $format=csv;gzip (csv gziped) ou gzip (json gziped)](./mdr-support-odata-query-$format)
* 616 : [API administration des namespace (permet de créer dynamiquement des namespaces)](./mdr-installation-parametrage)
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
* 586 : [support Prefer autoExpand sur GET many](./mdr-autres)
* 587 : [Prefer autoExpand est maintenant récursif](./mdr-autres)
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