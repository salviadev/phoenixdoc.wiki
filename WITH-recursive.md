

const data = await target.container.getData(OPOperation,{
  entities: {
    ua: {
      entityName: 'CAUniteOrga',
      select: ['code', 'refParent', 'libelle'],
      recursive: { code: 'refParent' },
      filter: { libelle: 'Ile de France' }
    }
  },
  join: [{ entity: 'ua', type: 'inner', condition: { classeur: 'ua.code' } }],
  select: ['code', 'libelle', 'ua.libelle'],
  sort: ['libelle'],
});
[Back to Home](./)