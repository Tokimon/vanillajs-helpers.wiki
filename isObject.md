# isObject(obj)

Indicates whether the object is a plain Object or not

### Parameters

- _`obj`_ (Object) - The object to examine
- **returns** (Boolean) - Whether the object is a plain Object or not

## Usage

```javascript
import isObject from 'vanillajs-helpers/isObject';

isObject({}); // -> true
isObject([]); // -> false
isObject(null); // -> false
```