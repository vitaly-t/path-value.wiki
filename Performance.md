This library was written with significant focus on performance.

Testing [resolvePath] across NodeJS v10 - v15 shows average speed of 4,000,000 resolutions per second:

<details>
<summary><b>test with a string</b></summary>

```ts
import {resolvePath} from 'path-value';

const obj = {
    first: {
        second: {
            value: 123
        }
    }
};

const start = Date.now();

for (let i = 0; i < 1000_000; i++) {
    resolvePath(obj, 'first.second.value');
}

console.log(Date.now() - start); // ~240ms (NodeJS v15)
```
</details>

That's 2 times faster than with [object-path] library.

This figure becomes 3-4 times better still when parameterized with an array, and not a string:

<details>
<summary><b>test with an array</b></summary>

```ts
import {resolvePath} from 'path-value';

const obj = {
    first: {
        second: {
            value: 123
        }
    }
};

const start = Date.now();

for (let i = 0; i < 1000_000; i++) {
    resolvePath(obj, ['first', 'second', 'value']);
}

console.log(Date.now() - start); // ~75ms (NodeJS v15)
```
</details>

That's about 7 times faster than with [object-path] library.

---

Last tested with `path-value` v0.7.1

[resolvePath]:https://github.com/vitaly-t/path-value/blob/main/src/resolve-path.ts#L17
[object-path]:https://github.com/mariocasciaro/object-path
