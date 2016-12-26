## isFunction(obj)

Indicates whether the object is a function or not

### Parameters

- _`obj`_ (Object) - The object to test
- **returns** (Boolean) - Is the object a function or not

## Usage

```javascript
import isFunction from 'vanillajs-helpers/isFunction';

isFunction(function() {}); // -> true
isFunction('function'); // -> false
```