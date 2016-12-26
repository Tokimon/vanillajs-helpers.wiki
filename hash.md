Generate a hash string from a given string (Built upon [this answer on stack overflow](http://stackoverflow.com/questions/7616461/generate-a-hash-from-string-in-javascript-jquery))

**Exported methods**

- [hash](#hashstr)
- [hashCode](#hashcodestr)

<br>

## hash(str)

Generates a unique hash string from a string

### Parameters

- _`str`_ (String) - String to convert
- **returns** (String) - The hashed string

## Usage

```javascript
import hash from 'vanillajs-helpers/hash';

hash('Hash this string'); // -> sg463l
```

<br><br>

## hashCode(str)

Generates a unique hash code from a string

### Parameters

- _`str`_ (String) - String to convert
- **returns** (Number) - A Numeric hash code generated from the string

## Usage

```javascript
import { hashCode } from 'vanillajs-helpers/hash';

hashCode('Hash this string'); // -> 1720121313
```