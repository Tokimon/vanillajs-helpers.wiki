## formatNumber(num[, decCount[, sep[, dec]]])

Formats a number with defined thousand and decimal separator, and a decimal limit  
(eg. 1234.567 -> '1,234.57')

### Parameters

- _`num`_ (Number) - Number to format
- _`decCount`_ (Number|String) - _[default=2]_ Decimal limitation expression (see '[limitDecimals](limitDecimals)' for details)
- _`sep`_ (Char) - _[default='.']_ Thousand separator
- _`dec`_ (Char) - _[default=',']_ Decimal separator
- **returns** (String) - Formatted number

### Usage

```javascript
import formatNumber from 'vanillajs-helpers/formatNumber';

// Default format
formatNumber(123456); // -> 123.456,00
// Custom format
formatNumber(123456, '>3', '-', ':'); // -> 123-456:000
```