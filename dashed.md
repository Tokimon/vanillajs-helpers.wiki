## dashed(input)

Transform phrase into a dashed phrase  
(eg. 'camelCase' -> 'camel-case' or 'spaced phrase' -> 'spaced-phrase')

### Parameters

- _`input`_ (String|_Settings_) - String to transform or settings for the transformer method
- **returns** (String|Function) - Transformed string or a transformer method

**_Settings_**
- _`numbers`_ (Boolean) - Create space between numbers

## Usage

Basic usage is to just pass in a string to the method to get the dashed word like so:

```javascript
import dashed from 'vanillajs-helpers/dashed';

dashed('some dashed phrase'); // -> some-dashed-phrase
```

But you can also pass in a settings object and get out a transformer method that can be used to transform the phrase:

```javascript
import dashed from 'vanillajs-helpers/dashed';

// Default settings
const dasher = dashed();
dasher('dash version1 beta'); // -> dash-version1-beta

// Adjusted settings
const dasher = dashed({ numbers: true });
dasher('dash version1 beta'); // -> dash-version-1-beta
```