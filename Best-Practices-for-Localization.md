## Backend
Use the function `container.t()`.

### Don't use variables

**Bad**

```typescript
const errMessage = 'File not found'; 
throw new Error(container.t(errMessage));
```

**Good**
```typescript
throw new Error(container.t('File not found'));

```
### Don't use string concatenation

**Bad**

```typescript
throw new Error(container.t('This is a very long string ' + 
  'if I had the energy to type more and more ...'));
```

**Good**
```typescript
throw new Error(container.t('This is a very long string \ 
if I had the energy to type more and more ...'));
```

### Don't use ES6's template strings

**Bad**

```typescript
const my_name = 'Joe Doe'.
const s = container.t(`hello ${my_name}, how are you doing`);
```

**Good**
```typescript
const my_name = 'Joe Doe'.
const s = container.t('hello {{0}}, how are you doing', my_name );
```

## FrontEnd

In code source of controllers  don't use localizable strings:

**Bad**

```typescript
 _ui.showModalForm({
  name: 'fraisfi/forms/fraisfi',
  meta: 'fraisfi/metas/fraisfi',
  controller: 'accession.sync.fraisfi.controller',
  options: {
    noClose: true,
    size: 'lg',
    title: 'Detail de frais financiers', buttons: [{ close: true, type: 'success', name: 'add', title: 'Fermer' }],
  }
}, { code: action.actionParams.code });
```

**Good**
```typescript
 _ui.showModalForm({
  name: 'fraisfi/forms/fraisfi',
  meta: 'fraisfi/metas/fraisfi',
  controller: 'accession.sync.fraisfi.controller',
  options: {
    noClose: true,
    size: 'lg',
    title: form.t.detailsFF, buttons: [{ close: true, type: 'success', name: 'add', title: form.t.close }],
  }
}, { code: action.actionParams.code });
```
In form "listeTrancheFraisFi" add resources "detailsFF" and "close ": 
```json
{
  "name": "listeTrancheFraisFi",
  "resources": {
    "detailsFF": "Detail de frais financiers",
    "close": "Fermer"
  }
}

```

  

[Back to Boc](./Boc)
