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



[Back to Formation](./Formation)