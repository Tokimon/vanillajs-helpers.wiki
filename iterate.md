Various iteration methods

## Methods

- [iterate](#iterableiterable-cb)
- [words](#wordsphrase-cb-sparator)

<br>

## iterate(iterable, cb)

Iterate over an object with numeric indexes (array-like) - use `return false` to break the loop prematurely.

**Note:** This method has been created as it was sometimes necessary to iterate non array collections (like a Node list), which doesn't include the native array methods (forEach, reduce etc.) and I found it silly to convert those to a real array before iterating.

### Parameters

- _iterable_ (Object|array) - Iteratable (Array-like) object
- _cb_ (Function) - Method to call on each iteration
- **returns** (Number) - Number of iterated items

### Usage

```javascript
import iterate from 'vanillajs-helpers/iterate';

// Iterating over an array
iterate([...], (item, i, obj) => { /* Return false to break */ });
// Iterating over an array-like object
iterate(document.querySelectorAll('.some-class'), (item, i, obj) => { /* Return false to break */ });
```

<br><br>

## words(phrase, cb[, separator])

Iterate over each word in a phrase

### Parameters

- _words_ (String) - String containing the words to iterate over
- _cb_ (Function) - Method to call on each word
- **returns** (Number) - Number of words iterated

### Usage

```javascript
import { words } from 'vanillajs-helpers/iterate';

// Iterating over a phrase
const length = words('iterate this phrase', (word, i, wordArray) => { /* Return false to break */ });
// length === 3
```

Iterating over a phrase and specifying the char to split on

```javascript
const length = words('iterate-this-phrase', (word, i, wordArray) => { /* Return false to break */ }, '-');
// length === 3
```

Iterating over a phrase and specifying the char to split on as a regular expression

```javascript
const length = words('iterate this-phrase', (word, i, wordArray) => { /* Return false to break */ }, /[\s-]+/);
// length === 3
```