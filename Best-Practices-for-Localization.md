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


## Front-End

[Back to Boc](./Boc)