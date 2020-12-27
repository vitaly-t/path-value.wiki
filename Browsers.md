This library's distribution package includes all necessary web files in `./dist/web` folder.

Including this library into your HTML page:

```html
<script src="./node_modules/path-value/dist/web/path-value.min.js"></script>
```

Namespace `pathValue` will contain all the functions:

```js
pathValue.resolveValue({value: 123}, 'value'); //=> 123
```
