# hexToRGB(hex)

Converts a Hexadecimal color to a RGB(A) color array

### Parameters

- _`hex`_ (String) - The Hexadecimal color (eg, '#2fd466')
- **returns** (Number[]) - The RGB(A) color array

## Usage

```javascript
import hexToRGB from 'vanillajs-helpers/hexToRGB';

hexToRGB('#2fd466'); // -> [47, 212, 102]

// And with alpha channel
hexToRGB('#2fd46680'); // -> [47, 212, 102, 0.5]
```