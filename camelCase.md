# camelCase(input)

Transform a phrase into a camelCased word (eg. 'camel case' -> 'camelCase')

### Parameters

- _`input`_ (String|_Settings_) - String to transform or settings for the transformer method
- **returns** (String|Function) - Transformed string or a transformer method

**_Settings_**
- _`numbers`_ (Boolean) - Create uppercase letter after numbers
- _`abbr`_ (Boolean) - Keep abbreviations uppercased
- _`upper`_ (Boolean) - Generate an uppercased CamelCase word

## Usage

Basic usage is to just pass in a string to the method to get the camel cased word like so:

```javascript
import camelCase from 'vanillajs-helpers/camelCase';

camelCase('Camel case THIS'); // -> camelCaseThis
```

But you can also pass in a settings object and get out a transformer method that can be used to transform the phrase:

```javascript
import camelCase from 'vanillajs-helpers/camelCase';

// Default settings
const caser = camelCase();
caser('data-value2-input'); // -> dataValue2input
caser('XML data input'); // -> XmlDataInput

// Adjusted settings
const caser = camelCase({ abbr: true, numbers: true, upper: true });
caser('data-VALUE2-input'); // -> DataVALUE2Input
caser('XML data input'); // -> XMLDataInput
```