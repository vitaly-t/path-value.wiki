### Access Array Elements

Array elements can be accessed via properties-indexes:

```ts
const obj = {
    data: ['first', 'second']
};

resolveValue(obj, 'data.0'); //=> 'first'

resolveValue(obj, 'data.1'); //=> 'second'
```
