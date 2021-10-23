* [Recettes](#recettess)
* [Paiements](#paiements)
* [Autres](#autres)

## Recettes
### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| AV  | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé / loué |
| DAT | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé |
| DAT_V | Dossier vente vendu  | **Facturé**|
| DAT_L | Dation encaissé vendu/livré  | **Reglé**|
| AF| Appel de fonds  | **Facturé** |
| EAF| Encaissement AF  | **Reglé** |
| ETMA| TMA  | **Engagé** si la tma est signé ou livré<br/>**PreEngagé** si la tma est devis |
| AFTMA  | Appel de fonds TMA  | **Facturé** |
| ECTMA  | Encaissement TMA  |  **Reglé** |
| DES  | Désistement  | **Reglé** sur le montant conservé |
| DG  | Dépôt de garantie  | Seulement pour les dossiers réservés<br/>**Reglé** |
| EFR  | Encaissement FR  | **Reglé** |
| FACTR  | Facture/Avoir Recette  | **Facturé**<br/> et **Engagé** si c'est une facture directe |
| CMDCLI| Commande client  | **Engagé** |
| A| Frais financiers  | **Engagé** et **Facturé** et **Reglé**|

### Détails d'affectation budgétaire

| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| AV | Code dossier | null | null | |
| DAT | Code dossier | null | null | |
| DAT_V | Code dossier |  Code dossier | null | |
| DAT_L | Code dossier |  Code dossier |  Code dossier | |
| AF | Code dossier | Code appel de fonds | null | |
| EAF | Code dossier | Code appel de fonds | Code encaissement | |
| EATMA | Code dossier TMA | null | null | |
| AFTMA | Code dossier TMA | Code appel de fonds | null | |
| ECTMA | Code dossier TMA | Code appel de fonds | Code encaissement | |
| DG | Code dossier | Code dépôt de garantie | Code dépôt de garantie | |
| DES | Code dossier | Code dossier | Code dossier | |
| EFR | Id facture recette| Id facture recette| Code encaissement | |
| FACTR | Id facture recette | Id facture recette| Id Montant | |
| CMDCLI| Id commande| Id commande | Id Montant  | |
| A | Code Frais financiers | Code Frais financiers | Code Frais financiers | |

## Dossiers Financement

### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| SUBV_E  | Arrêté de subvention  | **Engagé**  si décision favorable |
| PRET_E  | Signature de prêt  | **Engagé**  si décision favorable |
| FP_E  | Fonds propres  | **Engagé**  si décision favorable |
| SUBV_F  | Appel de fonds subvention   | **Facturé** |
| PRET_F  | Appel de fonds prêt  | **Facturé**  |
| FP_F | Appel de fonds Fonds propres  | **Facturé**  |
| SUBV_P | Encaissement subvention   | **Reglé** |
| PRET_P | Encaissement prêt  | **Reglé**  |
| FP_P | Encaissement Fonds propres  | **Reglé**  |

### Détails d'affectation budgétaire
| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| SUBV_E | Code dossier Fin ou code avenant | null | null | |
| PRET_E | Code dossier Fin ou code avenant | null | null | |
| FP_E | Code dossier Fin ou code avenant | null | null | |
| SUBV_F | Code dossier Fin | Code appel de fonds | null | |
| PRET_F | Code dossier Fin | Code appel de fonds | null | |
| FP_F | Code dossier Fin | Code appel de fonds | null | |
| SUBV_P | Code dossier Fin |  null | Code encaissement | |
| PRET_P | Code dossier Fin |  null | Code encaissement | |
| FP_P | Code dossier Fin | null | Code encaissement | |


## Paiements

### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| PAIE | Paiement  | **Reglé** |

### Détails d'affectation budgétaire
| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| PAIE  | Code lot de paiements | N° Facture / Situation | Code détail de paiements| |

## Autres

### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| OD | Opération diverse  | **Engagé**, **Facturé**, **Reglé**, **Engagé-Facturé**, **Facturé-Reglé**, **Engagé-Reglé**, **Engagé-Facturé-Reglé**  seleon l'impact budgétaire d'OD|

### Détails d'affectation budgétaire
| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| OD  | Code OD | Code OD | Code OD| |

[Back Accession Docs](./Accession)