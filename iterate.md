# iterate(iterable, cb)

Iterate over an object with numeric indexes (array-like) - use `return false` to break the loop prematurely.

**Note:**

I am still considering this methods viability as it is a bit redundant now that `for...of` and the various Array methods (`forEach` and friends) exists. But I needed a method where I could just give it any kind of collection (an object with numeric keys and a length) and iterate over it while being able to call `return false` to break the loop (a bit like jQuerys `each`) without having to waste resources on converting it to an Array first.  
But it is fundamentally a bit silly nowadays.

### Parameters

- _`collection`_ (Object|Array) - Collection to iterate over
- _`cb`_ (Function) - Method to call on each iteration
- **returns** (Number) - Number of iterated items

## Usage

```javascript
import iterate from 'vanillajs-helpers/iterate';

// Iterating over an array
const len = iterate([1,2,3], (item, i, obj) => { /* Do ya thang */ });
// len === 3

// Iterating over an array-like object
iterate(document.querySelectorAll('.some-class'), (item, i, obj) => { /* Do ya thang */ });
```