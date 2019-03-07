## DB Model 

## View Model

## Editing

``` typescript
    @boc.PropChange({
        constr: GPLotView,
        propName: 'expositionPrincipale',
    })
    public static async expositionPrincipaleChanged(target: GPLotView, msg: boc.Message) {
        if (target.idViewLotGroupement && target.estPrincipal) {
            const group = target.container.getInMemByIndex(GPLotView, target.idViewLotGroupement) as GPLotView;
            await group.set_expositionPrincipale(target.expositionPrincipale);
        }
        if (!target.readOnly) {
            if (target.mappings.inExpositionPrincipale) return;
            target.mappings.inExpositionPrincipale = true;
            try {
                const lotImmo = await this.loadLot(target);
                if (lotImmo) {
                    await lotImmo.set_expositionPrincipale(target.expositionPrincipale);
                }
            } finally {
                target.mappings.inExpositionPrincipale = false;
            }
        }
    }
    @boc.PropChange({
        constr: GPLotView,
        path: 'lot',
        propName: 'expositionPrincipale',
    })
    public static async expositionPrincipaleOfLotChanged(target: GPLotView, msg: boc.Message) {
        const modified = msg.initialTarget as RVLotImmo;
        if (modified.id === target.idLotImmo)
            await target.set_expositionPrincipale(modified.expositionPrincipale);
    }
    public static async loadLot(target: GPLotView): Promise<RVLotImmo> {
        let res: RVLotImmo = await target.lotImmo();
        if (!res) {
            const lot = await target.container.getOne<RVLotImmo>(RVLotImmo, { id: target.idLotImmo });
            if (lot) {
                await target.set_lotImmo(lot);
                lot.registerListener(target, 'lot');
            }
            res = lot;
        }
        return res;
    }
```