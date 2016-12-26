## chunkString(str[, size])

Split a String up into smaller strings of a give size (eg. 'ABCDEF' -> [AB,CD,EF])

### Parameters

- _`str`_ (String) - _[default='']_ String to split into smaller parts
- _`size`_ (Number) - _[default=2]_ The length of each chunk
- **returns** (Array\<String\>) - String split up into array of smaller strings of the given size

## Usage

```javascript
import chunkString from 'vanillajs-helpers/chunkString';

chunkString('abcdefghijkl'); // -> ['ab', 'cd', 'ef', 'gh', 'ij', 'kl']
chunkString('abcdefghijkl', 4); // -> ['abcd', 'efgh', 'ijkl']
```