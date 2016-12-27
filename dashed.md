# dashed(input[, dashNumbers])

Transform phrase into a dashed phrase  
(eg. 'camelCase' -> 'camel-case' or 'spaced phrase' -> 'spaced-phrase')

### Parameters

- _`str`_ (String) - String to transform or settings for the transformer method
- _`dashNumbers`_ (Boolean) - _[optional]_ Create dash around numbers
- **returns** (String|Function) - Transformed string or a transformer method

## Usage

```javascript
import dashed from 'vanillajs-helpers/dashed';

dashed('some dashed phrase'); // -> some-dashed-phrase
dasher('dash version1 beta', true); // -> dash-version-1-beta
```