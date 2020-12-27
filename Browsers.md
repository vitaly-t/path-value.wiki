This library's distribution includes all necessary web files in `./dist/web` folder.

You can either copy those locally, or include directly from the package:

```html
<script src="./node_modules/path-value/dist/web/path-value.min.js"></script>
```

Namespace `pathValue` contains all the functions:

```js
pathValue.resolveValue({value: 123}, 'value'); //=> 123
```
