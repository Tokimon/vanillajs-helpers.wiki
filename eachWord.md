## eachWord(phrase, cb[, separator])

Iterate over each word in a phrase

### Parameters

- _`phrase`_ (String) - String containing the words to iterate over
- _`cb`_ (Function) - Method to call on each word
- _`separator`_ (String|RegExp) - [default=/[- _,]+/] - Separator char/regular expression to split the words by
- **returns** (Number) - Number of words iterated

## Usage

```javascript
import eachWord from 'vanillajs-helpers/eachWord';

// Default settings
eachWord('Hello JS World-Championship', word => console.log(word));
// Hello
// JS
// World
// Championship
// 4


// With specified separator
eachWord('Hello JS World-Championship', word => console.log(word), ' ');
// Hello
// JS
// World-Championship
// 3
```