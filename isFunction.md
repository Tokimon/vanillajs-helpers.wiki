## isFunction(obj)

Indicates whether the object is a function or not

### Parameters

- _obj_ (Object) - The object to test
- **returns** (Boolean) - Is the object a function or not

### Usage

```javascript
import { isFunction } from 'vanillajs-helpers/objectType';

isFunction(function() {}); // -> true
```