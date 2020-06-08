### Mapping de colonnes des références de documents joints

| Colonne  | Mapper à | Valeur
| ------------- | ------------- | ------------- |
| ref0  | Type de documents | MODELE ou DOCUMENT
| ref1 | Thème ou objet | DossierClient, LotImmo, ...
| ref2 | Code Opération  | |
| ref3 | Code Tranche travaux  |  |
| ref4 | Code Tranche commerciale |  |
| ref5 | Code Dossier client  |  |
| ref6 | Code TMA  |  |
| ref7  | Code Lot |  |
| ref8  | Code de la pièce  | Code  de tous les autres objets non connu |

### Colonnes de références renseignées pour les différents thèmes

| Thème ou objet | Titre | Colonnes renseignées 
| ------------- | ------------- | ------------- |
| Societe | Société | Thème et code pièce |
| Tiers | Tiers | Thème et code pièce |
| Operation | Opération |  Thème et code opération |
| VersionOpe | Version |  Thème, code opération et code pièce |
| TrancheTrvx | Tranche travaux | Thème, code opération et code tranche travaux |
| TrancheComm | Tranche commerciale | Thème, code opération et code tranche commerciale |
| DossierClient | Dossier | Thème, code opération et code dossier |
| LotImmo | Lot | Thème, code opération et code Lot |
| TMA | TMA | Thème, code opération et code TMA |
| AppelFond | Appel de fonds | Thème, code opération et code pièce |
| Encaissement | Encaissement |  Thème, code opération et code pièce |
| ProgrammeOpe | Programme |  Thème, code opération et code pièce |
| EventOpe | Evénement |  Thème, code opération et code pièce |
| BonCommande | Bon de commande |  Thème, code opération et code pièce |
| Facture | Facture |  Thème, code opération et code pièce |
| FactureRec | Facture recette |  Thème, code opération et code pièce |
| Marche | Marché | Thème, code opération et code pièce |
| Situation | Situation | Thème, code opération et code pièce |
| OD | OD | Thème, code opération et code pièce |
| Budget | Budget | Thème, code opération et code pièce |
| MarcheBonCommande | Marché à bon de commande | Thème, code opération et code pièce |

Noter qu'il y a en plus la colonne type de documents qui est renseignée (Document : pièce-jointe, Modèle pour publipostage)

[Back Accession Docs](./Accession)