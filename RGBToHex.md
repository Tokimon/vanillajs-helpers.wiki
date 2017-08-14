# RGBToHex(r[, g, b, a])

Transforms an RGB array into a hex color

### Parameters

- _`r`_ (Number|Number[]) - Red color saturation (0-255) if Array it assumed to be the full RGB color
- _`g`_ (Number) - _[optional]_ Green color saturation (0-255) (ignored if `r` = Array)
- _`b`_ (Number) - _[optional]_ Blue color saturation (0-255) (ignored if `r` = Array)
- _`a`_ (Number) - _[optional]_ Alpha channel percentage (0-1/0-100) (ignored if `r` = Array)
- **returns** (Boolean) - Hex color representation (eg. '#2fd466')

## Usage

```javascript
import RGBToHex from 'vanillajs-helpers/RGBToHex';

RGBToHex([123, 30, 255]); // -> #7b1eff
RGBToHex(123, 30, 255); // -> #7b1eff
RGBToHex(123, 30, 255, 50); // -> #7b1eff80
RGBToHex(123, 30, 255, 0.5); // -> #7b1eff80
```