## objectType(obj)

Returns the type of the object as a string.

### Parameters

- _obj_ (Object) - The object to test
- **returns** (String) - The name of the object type

### Usage

```javascript
import { objectType } from 'vanillajs-helpers/objectType';

objectType('string'); // -> 'string'
objectType(123); // -> 'number'
// etc.
```