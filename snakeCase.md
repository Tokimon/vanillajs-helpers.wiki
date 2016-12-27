# snakeCase(str[, separateNumbers])

Indicates whether the object is an Array or not

### Parameters

- _`str`_ (String) - String to transform
- _`separateNumbers`_ (Boolean) - Add underscore before numbers
- **returns** (String) - Transformed string

## Usage

```javascript
import snakeCase from 'vanillajs-helpers/snakeCase';

snakeCase('camelCased'); // -> camel_cased
snakeCase('data-value2', true); // -> data_value_2
```