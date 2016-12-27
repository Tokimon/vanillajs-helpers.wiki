# uniqueArray(obj)

Filter out any duplicate values from an array

### Parameters

- _`obj`_ (Object) - Array that needs unique values
- **returns** (Boolean) - An Array with only unique values

## Usage

```javascript
import uniqueArray from 'vanillajs-helpers/uniqueArray';

uniqueArray(); // -> []
uniqueArray([1,2,3,2,4]); // -> [1,2,3,4]
```