# objectType(obj)

Returns the type of an object

### Parameters

- _`obj`_ (Object) - The object to examine
- **returns** (String) - The name of the object type

## Usage

```javascript
import { objectType } from 'vanillajs-helpers/objectType';

objectType('string'); // -> 'string'
objectType(123); // -> 'number'
// etc.
```