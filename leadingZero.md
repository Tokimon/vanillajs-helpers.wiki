# leadingZero(num[, len])

Makes sure a given number is a certain length and fills excess space with zeroes (0)

### Parameters

- _`num`_ (Number|String) - The Number to add zeroes before
- _`len`_ (Number) - _[default=2]_ The Minimum length of the number
- **returns** (String) - The Number with zeroes added before it

## Usage

```javascript
import leadingZero from 'vanillajs-helpers/leadingZero';

// Default length
leadingZero(1); // -> 01

// Custom length
leadingZero(123, 6); // -> 000123
```