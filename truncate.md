# truncate(str, maxLength[, end])

Limits a string to a given number of characters and adds '...' after

### Parameters

- _`str`_ (String) - The string to limit
- _`maxLength`_ (Number) - Max length allowed for the string
- _`end`_ (String) - _[default='...']_ String to add at the end of the string if the string has been truncated
- **returns** (String) - The truncated string

## Usage

```javascript
import truncate from 'vanillajs-helpers/truncate';

// With no max length
truncate('Truncate this phrase with many characters'); // -> 'Truncate this phrase with many characters'

// With default ending
truncate('Truncate this phrase with many characters', 5); // -> 'Trunc...'

// With custom ending
truncate('Truncate this phrase with many characters', 5, '??'); // -> 'Trunc??'

// String shorter than max length
truncate('Truncate', 10); // -> 'Truncate'
```