Various methods to trim a string

**Exported methods**

- [trim](#trimstr-char)
- [trimLeft](#trimleftstr-char)
- [trimRight](#trimrightstr-char)

<br>

# trim(str[, char])

Trim given chars from both sides of a string

### Parameters

- _`str`_ (String) - String to trim
- _`char`_ (String|RegExp) - _[default='\\s']_ String to trim
- **returns** (String) - Trimmed string

## Usage

```javascript
import trim from 'vanillajs-helpers/trim';

trim('  Trim me  '); // -> 'Trim me'
trim('--  Trim me  --', '[- ]'); // -> 'Trim me'
trim('- _Trim me_- ', /[-_ ]/); // -> 'Trim me'
```

<br><br>

# trimLeft(str[, char])

Trim given chars from the left side of a string

### Parameters

- _`str`_ (String) - String to trim
- _`char`_ (String|RegExp) - _[default='\\s']_ String to trim
- **returns** (String) - Trimmed string

## Usage

```javascript
import trimLeft from 'vanillajs-helpers/trimLeft';

trimLeft('  Trim me  '); // -> 'Trim me  '
trimLeft('--  Trim me  --', '[- ]'); // -> 'Trim me  --'
trimLeft('- _Trim me_- ', /[-_ ]/); // -> 'Trim me_- '
```

<br><br>

# trimRight(str[, char])

Trim given chars from the right side of a string

### Parameters

- _`str`_ (String) - String to trim
- _`char`_ (String|RegExp) - _[default='\\s']_ String to trim
- **returns** (String) - Trimmed string

## Usage

```javascript
import trimRight from 'vanillajs-helpers/trimRight';

trimRight('  Trim me  '); // -> '  Trim me'
trimRight('--  Trim me  --', '[- ]'); // -> '--  Trim me'
trimRight('- _Trim me_- ', /[-_ ]/); // -> '- _Trim me'
```