## Recettes
### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| AV  | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé / loué |
| DAT | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé |
| DAT_V | Dossier vente vendu  | **Facturé**|
| DAT_L | Dossier vente livré  | **Reglé**|
| AF| Appel de fonds  | **Facturé** |
| EAF| Encaissement AF  | **Reglé** |
| ETMA| TMA  | **Engagé** si la tma est signé ou livré<br/>**PreEngagé** si la tma est devis |
| AFTMA  | Appel de fonds TMA  | **Facturé** |
| ECTMA  | Encaissement TMA  |  **Reglé** |
| DES  | Désistement  | **Reglé** sur le montant conservé |
| DG  | Dépôt de garantie  | Seulement pour les dossiers réservés<br/>**Reglé** |
| EFR  | Encaissement FR  | **Reglé** |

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

## Dossiers Financement

### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| S  | Arrêté de subvention  | **Engagé**  si décision favorable |
| P  | Signature de prêt  | **Engagé**  si décision favorable |
| FP  | Fonds propres  | **Engagé**  si décision favorable |
| AS  | Appel de fonds subvention   | **Facture** |
| AP  | Appel de fonds prêt  | **Facture**  |
| AFP | Appel de fonds Fonds propres  | **Facture**  |
| ES | Encaissement subvention   | **Reglé** |
| EP | Encaissement prêt  | **Reglé**  |
| EFP | Encaissement Fonds propres  | **Reglé**  |

### Détails d'affectation budgétaire
| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| S | Code dossier Fin | null | null | |
| P | Code dossier Fin | null | null | |
| FP | Code dossier Fin | null | null | |
| AS | Code dossier Fin | Code appel de fonds | null | |
| AP | Code dossier Fin | Code appel de fonds | null | |
| AFP | Code dossier Fin | Code appel de fonds | null | |
| ES | Code dossier Fin |  null | Code encaissement | |
| EP | Code dossier Fin |  null | Code encaissement | |
| EFP | Code dossier Fin | null | Code encaissement | |

[Back Accession Docs](./Accession)