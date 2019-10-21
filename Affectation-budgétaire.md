### Types des affectation budgétaire

| TypeMnt  | Title | Statut |
| ------------- | ------------- | ------------- |
| AV  | Dossier vente  | **Engage**  si le dossier est vendu ou livré<br/>**PreEngage** si le dossier est réservé |
| DAT | Dossier vente  | **Engage**  montant de dation |
| AF| Appel de fonds  | **Facturé** |
| EAF| Encaissement AF  | **Engage** |
| ETMA| TMA  | **Engage** si la tma est signé ou livré<br/>**PreEngage** si la tma est devis |
| AFTMA  | Appel de fonds TMA  | **Facturé** |
| ECTMA  | Encaissement TMA  |  **Engage** |
| DES  | Désistement  | **Engage** sur le montant conservé |
| DG  | Dépôt de garantie  | Seulement pour les dossiers réservés<br/>**Engage** |
| R  | Encaissement FR  | **Engage** |

### Détails d'affectation budgétaire

| TypeMnt  | IdContrat | IdFact | IdMnt | Poste |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| AV | Code dossier | null | null | |
| DAT | Code dossier | null | null | |
| AF | Code dossier | Code appel de fonds | null | |
| EAF | Code dossier | Code appel de fonds | Code encaissement | |
| EATMA | Code dossier TMA | null | null | |
| AFTMA | Code dossier TMA | Code appel de fonds | null | |
| ECTMA | Code dossier TMA | Code appel de fonds | Code encaissement | |
| DG | Code dossier | null | Code dépôt de garantie | |
| DES | Code dossier | null | null | |
| R | Code encaissement| Id facture recette| Code encaissement détail | |


[Back Accession Docs](./Accession)