### access array elements

Array elements can be accessed via properties-indexes:

```ts
import {resolveValue} from 'path-value';

const obj = {
    data: ['first', 'second']
};

resolveValue(obj, 'data.0'); //=> 'first'

resolveValue(obj, 'data.1'); //=> 'second'
```

### property with dot in the name

To resolve a property that has a dot in its name, path has to be an array of properties:

```ts
import {resolveValue} from 'path-value';

const obj = {
    data : {
        'first.second': 123
    }
};

resolveValue(obj, ['data', 'first.second']); //=> 123
```

### error on missing property

