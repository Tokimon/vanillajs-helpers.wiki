# pascalCase(str)

Transform a phrase into a PascalCased word

(Syntactic sugar for [`camelCase({ upper: true })(str)`](camelCase))

### Parameters

- _`str`_ (String) - String to transform
- **returns** (String) - Transformed string

## Usage

```javascript
import pascalCase from 'vanillajs-helpers/pascalCase';

// Space separated
pascalCase('Pascal case THIS'); // -> PascalCaseThis
pascalCase('Pascal-case-THIS'); // -> PascalCaseThis
pascalCase('Pascal-case THIS_linE'); // -> PascalCaseThisLine
```