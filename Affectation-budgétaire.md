### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| AV  | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé |
| DAT | Dossier vente  | **Engagé**  si le dossier est vendu ou livré<br/>**PreEngagé** si le dossier est réservé |
| DAT_V | Dossier vente vendu  | **Facturé**|
| DAT_L | Dossier vente livré  | **Reglé**|
| AF| Appel de fonds  | **Facturé** |
| EAF| Encaissement AF  | **Reglé** |
| ETMA| TMA  | **Engagé** si la tma est signé ou livré<br/>**PreEngagé** si la tma est devis |
| AFTMA  | Appel de fonds TMA  | **Facturé** |
| ECTMA  | Encaissement TMA  |  **Reglé** |
| DES  | Désistement  | **Reglé** sur le montant conservé |
| RV  | Résolution vente  | **Reglé** sur le montant conservé |
| DG  | Dépôt de garantie  | Seulement pour les dossiers réservés<br/>**Reglé** |
| R  | Encaissement FR  | **Reglé** |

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
| RV | Code dossier | Code dossier | Code dossier | |
| R | Code encaissement| Id facture recette| Code encaissement détail | |


[Back Accession Docs](./Accession)