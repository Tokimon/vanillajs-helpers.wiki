# leftPad(str, [len, [char]])

Pads a string to the left with a given character (much like [leadingZero](leadingZero))

### Parameters

- _`str`_ (String) - The string to pad
- _`len`_ (Number) - [default=0] A minimum lenth of the string
- _`char`_ (String) - [default=' '] The character to pad the string with
- **returns** (String) - The padded string

## Usage

```javascript
import leftPad from 'vanillajs-helpers/leftPad';

leftPad('abc'); // -> 'abc'
leftPad('abc', 5); // -> '  abc'
leftPad('abc', 5, '-'); // -> '--abc'
```