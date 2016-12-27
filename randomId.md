# randomId([length])

Generate a random id of the desired length

### Parameters

- _`length`_ (Number) - _[default=10]_ The desired length of the random Id
- **returns** (String) - A random generated string as a mix of characters and numbers

## Usage

```javascript
import randomId from 'vanillajs-helpers/randomId';

// Default length (10)
randomId(); // -> 'pch6r2mjct'

// Length 50
randomId(50); // -> '9g0bzgoomeuwi7iuh054dvx6rts28z2kfu4asarhw5ye7sc3di'
```