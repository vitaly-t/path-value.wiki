Examples for a few interesting special cases.

### Accessing array elements

Array elements can be accessed via properties-indexes:

```ts
import {resolveValue} from 'path-value';

const obj = {
    data: ['first', {value: 'second'}]
};

resolveValue(obj, 'data.0'); //=> 'first'
resolveValue(obj, 'data.1.value'); //=> 'second'

// when path is an array, you can pass indexes as either strings or numbers:
resolveValue(obj, ['data', '0']); //=> 'first'
resolveValue(obj, ['data', 0]); //=> 'first'

resolveValue(obj, ['data', '1', 'value']); //=> 'second'
resolveValue(obj, ['data', 1, 'value']); //=> 'second'
```

JavaScript evaluates `.0` syntax naturally, so it is very fast, while parsing `[0]` brings a significant performance penalty, plus creates ambiguities as to recognizing and handling invalid inputs. This library's focus is on simplicity and high [performance](https://github.com/vitaly-t/path-value/wiki/Performance).

### Properties with dot in the name

To resolve a property that has a dot in its name, `path` has to be an array of property names:

```ts
import {resolveValue} from 'path-value';

const obj = {
    data : {
        'first.second': 123
    }
};

resolveValue(obj, ['data', 'first.second']); //=> 123
```

### Error on missing properties

When the last property does not exist, low-level function [resolvePath] sets `exists: false` flag in the returned descriptor.

Function [resolveIfExists] is primarily an example that shows you how flag `exists` can be used:

```ts
import {IPathOptions, PathInput, resolvePath, validatePathResult} from 'path-value';

export function resolveIfExists(this: any, target: any, path: PathInput, options?: IPathOptions): any {
    const res = resolvePath.call(this, target, path, options);
    validatePathResult(res);
    if (!res.exists) {
        const lastName = JSON.stringify(res.chain[res.chain.length - 1]);
        throw new Error(`Property ${lastName} doesn't exist.`);
    }
    return res.value;
}
```

You can either implement it your own way, or just use the existing function:

```ts
import {resolveIfExists} from 'path-value';

const obj = {
    first: {}
};

try {
        const value = resolveIfExists(obj, 'first.second');
} catch(e) {
    // e = Error: Property "second" doesn't exist.
}
```

[resolveIfExists]:https://github.com/vitaly-t/path-value/blob/main/src/resolve-exists.ts#L21
[resolvePath]:https://github.com/vitaly-t/path-value/blob/main/src/resolve-path.ts#L17
