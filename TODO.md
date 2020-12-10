Consider the following simplified implementation, to optimize the code:

```js
function getKey(obj, key) {
    return key.split('.').reduce((a, b) => a && a[b], obj);
}
```