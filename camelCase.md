## camelCase(str)

Transform a phrase into a camelCased word (eg. 'camel case' -> 'camelCase')

### Parameters

- _str_ (String) - String to transform
- _separator_ (String) - [default=" "] Separator between words
- **returns** (String) - Transformed string

### Usage

```javascript
import camelCase from 'vanillajs-helpers/camelCase';

// Space separated
camelCase('Camel case THIS'); // -> camelCaseThis
// Special char seperator
camelCase('Camel-case-THIS', '-'); // -> camelCaseThis
// Reg Ex seperator
camelCase('Camel-case THIS_linE', '[ -_]'); // -> camelCaseThisLine
```