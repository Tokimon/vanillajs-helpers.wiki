# phrasify(input)

Transform phrase into a space separated phrase

**Note**

Right now this method is not considering special chars like éàè etc. so they will be stripped away.  
It is the base of the various Casing methods ([camelCase](camelCase), [snakeCase](snakeCase) etc.)

### Parameters

- _`input`_ (String|Settings) - String to transform or settings for the transformer method
- **returns** (String|Function) - Transformed string or a transformer method

**_Settings_**

- _`numbers`_ (Boolean) - Create space between numbers

## Usage

```javascript
import phrasify from 'vanillajs-helpers/phrasify';

phrasify('camelCase'); // -> camel Case
phrasify('dashed-phrase'); // -> dashed phrase
phrasify({ numbers: true })('data-value2'); // -> data value 2
```