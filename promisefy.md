# promisefy(fn)

Converts a callback based action into returning a Promise instead (assuming that the callback has the standard `(err, data)` format).

### Parameters

- _`fn`_ (Object) - The function you want to return a promise instead of using callback
- **returns** (Boolean) - A version of the given function that now retuns a promise once executed.

## Usage

```javascript
import fs from 'fs';
import promisefy from 'vanillajs-helpers/promisefy';

const read = promisefy(fs.readFile.bind(fs));

read('some/path/to/a/file.txt')
  .then((fileContent) => { /* Handle content */ })
  .catch((err) => { /* Handle Error */ })
```