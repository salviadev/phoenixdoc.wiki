# Données publiques inter-tenants
J'ai une entité pour laquelle je voudrais livrer un pré paramétrage par défaut qui soit visible par tous les tenants.
En même temps chaque tenant peut aussi créer ses propres instances privées.
Pour gérer ce besoin le MDR ajoute automatiquement le filtre (tenantId = <xx> or tenantId = 0). Uniquement dans le cas GET.
Ainsi on utilisera le nombre magique zéro pour stocker les données de pré paramétrage visible par tous en lecture.





[Back to Utilisation](./mdr-utilisation)