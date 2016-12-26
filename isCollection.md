## isCollection(obj)

Determines whether a given object is a collection or not (Object with length and numeric keys)

### Parameters

- _`obj`_ (Object) - The object to examine
- **returns** (Boolean) - Whether the object is a collection or not

## Usage

```javascript
import isCollection from 'vanillajs-helpers/isCollection';

isCollection([1, 2, 3]); // -> true
isCollection('Some string'); // -> true
isCollection({}); // -> false
```