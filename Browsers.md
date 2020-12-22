The easiest way to use this library from a browser is via TypeScript, so you can bundle it any way you want. And that's why this library doesn't ship with the browser file, to avoid bloating.

If, however, you do need to include it manually into an HTML page, you can create such browser-compatible file yourself, using [Browserify], as shown in the example below.

Below we generate a single `path-value.js` file, with the complete library, which then can be included directly into any HTML page, with all types available from `pv` namespace.

1. Create a `generate` folder somewhere, and make it current.
2. Install [Browserify], by running `npm i browserify`
3. Install `path-value`, by running `npm i path-value`
4. Make folder `node_modules/browserify/bin` current
5. Run `node cmd.js ../../path-value/dist/index.js -o path-value.js -s pv`
6. Copy generated `path-value.js` file into your project

Now any HTML file that includes `path-value.js` will be able to access all types via `pv` namespace:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <script src="./path-value.js"></script>
</head>
<body>
    <script>
        console.log(new cs.ConnectionString('test://localhost:123'));
        // You also have access to cs.HostType
    </script>
</body>
</html>
```

P.S. You will also want to [uglify] production version of the `cs.js` file.

[main page]:https://github.com/vitaly-t/connection-string#usage
[Browserify]:http://browserify.org/
[uglify]:https://github.com/mishoo/UglifyJS
