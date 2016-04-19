## iterable([obj[, arr]])

Transfers the indexes and length of an Array to a given Object, thus making it iterable without being an actual array.

### Parameters

- _obj_ (Object) - [default={}] Object to make iterable
- _arr_ (Array) - [default=[]] Array to transfer keys from
- **returns** (Object) - The iterable object

### Usage

```javascript
import iterable from 'vanillajs-helpers/iterable';

const obj = iterable({}, ['one', 'two', 'three']);
obj.length; // -> 3
obj[1]; // -> 'two'
isArray(obj) // -> false
```