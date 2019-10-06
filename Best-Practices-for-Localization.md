* [Back-End](#back-end)
* [Front-End](#front-en)

## Back-End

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

## Front-End

[Back to Boc](./Boc)