### Backend

Définition de lookup `AccessionRV/src/lib/data-factories/find-tiers.ts`

```typescript
import * as boc from '@phoenix/boc';
import { DataDriverNames } from '../interfaces';

const findTiersDataFactorySettings: boc.FindDataFactorySettings = {
    datasetName: 'Tiers',
    entityName: 'Tiers',
    findOptions: {
        count: true,
        sort: 'code',
        select: ['code', 'libelle'],
        limit: 5,
    },
    metadataName: 'AccessionRV',
    objectStoreName: DataDriverNames.SpoDirect
};

export const findTiersDataFactory = new boc.FindDataFactory(findTiersDataFactorySettings);
``` 

Register Lookup `AccessionRV/src/lib/data-factories/index.ts`:

```typescript
import { DataFactory } from '@phoenix/boc';
import { findAllDataFactory } from './find-all';
import { findArticleDataFactory } from './find-article';
import { findTiersDataFactory } from './find-tiers';

export const dataFactories: DataFactory[] = [
    findArticleDataFactory,
    findTiersDataFactory,
    findAllDataFactory,
];
```

Rules:

Regardez `@boc.ModelChanged` et `@boc.PropChange de codeTiers`

```typescript
import * as boc from '@phoenix/boc';
import { Facture } from '../../../../models/Facture';
import { FactureDetail } from '../../../../models/FactureDetail';
import { Tiers } from '../../../../models/Tiers';
import { FactureDetailView } from '../../../../views/factures/detail/FactureDetailView';
import { FactureMntView } from '../../../../views/factures/detail/FactureMntView';

const ACTIONS = {
    remove: 'lignes.remove',
    add: 'lignes.add',
};
@boc.ClsInfo({
    isRules: true,
    metadata: 'Accession'
})
export class FactureDetailViewRules {
    public static initMetadata(m: boc.ModelMetadata) {
        m.registerActions(FactureDetailView,
            {
                id: ACTIONS.remove,
                title: ACTIONS.remove,
                saveAfter: false,
            },
            {
                id: ACTIONS.add,
                title: ACTIONS.remove,
                saveAfter: false,
            }
        );
    }
    @boc.ObjectInit({
        constr: FactureDetailView,
    })
    private static async init(target: FactureDetailView, msg: boc.Message) {
        const c = target.container;
        const facture = msg.data.code ? await c.getOne<Facture>(Facture, { code: msg.data.code }) :
            await c.createNew<Facture>(Facture);
        if (!facture) {
            throw new boc.FatalError(c.t('La facture "{{0}}" n\'existe pas.', msg.data.code));
        }
        await target.set_model(facture);
    }

    @boc.Action({
        constr: FactureDetailView,
        actionId: ACTIONS.add,
    })
    private static async addLine(target: FactureDetailView, msg: boc.Message) {
        const c = target.container;
        if (target.model) {
            const item = await c.createNew<FactureDetail>(FactureDetail);
            await target.model.details.link(item);
        }
    }

    @boc.Action({
        constr: FactureDetailView,
        actionId: ACTIONS.remove,
    })
    private static async removeLine(target: FactureDetailView, msg: boc.Message) {
        if (msg.data && msg.data.length) {
            const ids = msg.data;
            const allItems = await target.lignes.toArray();
            const itemsToRemove = boc.ObjectFilter.filter<FactureMntView>({ id: { $in: ids } }, allItems);

            for (const item of itemsToRemove) {
                const model = item.model;
                await model.toDelete();
            }
        }
    }
    @boc.ModelChanged({
        constr: FactureDetailView,
    })
    private static async modelChanged(target: FactureDetailView, msg: boc.Message) {
        const tiers = target.model ? await target.model.tiers() : null;
        target.mappings.fromModel = true;
        try {
            await target.set_codeTiers(tiers?.code);
            await target.set_libTiers(tiers?.libelle);
        } finally {
            target.mappings.fromModel = false;

        }
    }
    @boc.PropChange({
        constr: FactureDetailView,
        propName: ['codeTiers']
    })
    private static async codeTiersChanged(target: FactureDetailView, msg: boc.Message) {
        if (target.mappings.fromModel) return;
        const tiers = target.codeTiers ? await target.container.getOne<Tiers>(Tiers, { code: target.codeTiers }) : null;
        await target.model.set_tiers(tiers);
    }
}

```
### Frontend
Regardez lookup ``tiers``.

```json
{
  "type": "object",
  "properties": {
    "id": {
      "type": "integer"
    },
    "code": {
      "title": "Code",
      "type": "string"
    },
    "libelle": {
      "title": "Libelle",
      "type": "string"
    },
    "codeTiers": {
      "title": "Code Tiers",
      "type": "string"
    },
    "libTiers": {
      "title": "Tiers",
      "type": "string"
    },
    "lignes": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/lineDef"
      },
      "links": {
        "add": {
          "title": "Montant",
          "isNew": true
        },
        "remove": {
          "isRemove": true,
          "confirm": true,
          "select": {
            "multiselect": false
          }
        }
      }
    }
  },
  "states": {
    "libelle": {
      "isMandatory": true
    }
  },
  "links": {
    "save": {
      "isSave": true
    }
  },
  "lookups": {
    "tiers": {
      "data": {
        "$type": "find",
        "$params": {
          "$entity": "Tiers",
          "$orderby": "code"
        }
      },
      "schema": {
        "type": "object",
        "properties": {
          "documents": {
            "type": "array",
            "items": {
              "type": "object",
              "name": "Tiers",
              "primaryKey": "code",
              "properties": {
                "code": {
                  "type": "string",
                  "title": "Code",
                  "capabilities": "searchable,sortable,filtrable"
                },
                "libelle": {
                  "title": "Libellé",
                  "type": "string",
                  "capabilities": "searchable,sortable,filtrable"
                }
              }
            }
          }
        }
      },
      "mapping": {
        "codeTiers": "code",
        "libTiers": "libelle"
      }
    }
  },
  "definitions": {
    "lineDef": {
      "type": "object",
      "primaryKey": "id",
      "properties": {
        "id": {
          "type": "integer"
        },
        "codeArticle": {
          "title": "Code Article",
          "type": "string"
        },
        "libArticle": {
          "title": "Article",
          "type": "string"
        },
        "montant": {
          "title": "Montant",
          "type": "number",
          "format": "money"
        },
        "libelle": {
          "title": "Libelle",
          "type": "string"
        }
      },
      "lookups": {
        "articles": {
          "data": {
            "$type": "find",
            "$params": {
              "$entity": "Article",
              "$orderby": "code"
            }
          },
          "schema": {
            "type": "object",
            "properties": {
              "documents": {
                "type": "array",
                "items": {
                  "type": "object",
                  "name": "Tiers",
                  "primaryKey": "code",
                  "properties": {
                    "code": {
                      "type": "string",
                      "title": "Code",
                      "capabilities": "searchable,sortable,filtrable"
                    },
                    "libelle": {
                      "title": "Libellé",
                      "type": "string",
                      "capabilities": "searchable,sortable,filtrable"
                    }
                  }
                }
              }
            }
          },
          "mapping": {
            "codeArticle": "code",
            "libArticle": "libelle"
          }
        }
      }
    }
  }
}
```


[Back to Formation](./Formation)