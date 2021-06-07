Dans le répertoire  `AccessionRV/src/lib/rules/orders/views/article` créez le fichier `ArticleDatailViewRules.ts`

```typescript
import * as boc from '@phoenix/boc';
import { Article } from '../../../../models/Article';
import { ArticleDetailView, ArticleDetailViewTabs } from '../../../../views/article/detail/ArticleDetailView';

@boc.ClsInfo({
    isRules: true,
    metadata: 'Accession'
})
export class ArticleDatailViewRules {
    @boc.ObjectInit({
        constr: ArticleDetailView,
    })
    private static async init(target: ArticleDetailView, msg: boc.Message) {
        const c = target.container;
        const article = msg.data.code ? await c.getOne<Article>(Article, { code: msg.data.code }) :
            await c.createNew<Article>(Article);
        if (!article) {
            throw new boc.FatalError(c.t('L\'article "{{0}}" n\'existe pas.', msg.data.code));
        }
        await target.set_tabs(ArticleDetailViewTabs.I);
    }
}
```

Compilez: `gulp` 

[Back to Formation](./Formation)

