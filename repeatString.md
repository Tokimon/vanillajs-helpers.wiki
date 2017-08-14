# repeatString(hex)

Creates a string with a given character (or string) repeated x number of times

### Parameters

- _`char`_ (String) - The character (or string) to repeat
- _`len`_ (Number) - [default=0] The max repetitions
- **returns** (String) - The string with the char repeated

## Usage

```javascript
import repeatString from 'vanillajs-helpers/repeatString';

repeatString('-'); // -> ''
repeatString('-', 5); // -> '-----'
```