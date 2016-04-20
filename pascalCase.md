## pascalCase(str)

Transform a phrase into a PascalCased word

### Parameters

- _str_ (String) - String to transform
- _separator_ (String) - [default=" "] Separator between words
- **returns** (String) - Transformed string

### Usage

```javascript
import pascalCase from 'vanillajs-helpers/pascalCase';

// Space separated
pascalCase('Pascal case THIS'); // -> PascalCaseThis
// Special char seperator
pascalCase('Pascal-case-THIS', '-'); // -> PascalCaseThis
// Reg Ex seperator
pascalCase('Pascal-case THIS_linE', '[ -_]'); // -> PascalCaseThisLine
```