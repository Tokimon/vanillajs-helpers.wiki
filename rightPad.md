# rightPad(str, [len, [char]])

Pads a string to the right with a given character (the inverse of [leftPad](leftPad))

### Parameters

- _`str`_ (String) - The string to pad
- _`len`_ (Number) - [default=0] A minimum lenth of the string
- _`char`_ (String) - [default=' '] The character to pad the string with
- **returns** (String) - The padded string

## Usage

```javascript
import rightPad from 'vanillajs-helpers/rightPad';

rightPad('abc'); // -> 'abc'
rightPad('abc', 5); // -> 'abc  '
rightPad('abc', 5, '-'); // -> 'abc--'
```