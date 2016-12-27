# RGBToHex(r[, g, b])

Indicates whether the object is an Array or not

### Parameters

- _`r`_ (Number|Array) - Red color saturation (0-255) if Array it assumed to be the full RGB color
- _`g`_ (Number) - _[optional]_ Green color saturation (0-255) (ignored if `r` = Array)
- _`b`_ (Number) - _[optional]_ Blue color saturation (0-255) (ignored if `r` = Array)
- **returns** (Boolean) - Hex color representation (eg. '#2fd466')

## Usage

```javascript
import RGBToHex from 'vanillajs-helpers/RGBToHex';

RGBToHex([123, 30, 255]); // -> #7b1eff
RGBToHex(123, 30, 255); // -> #7b1eff
```