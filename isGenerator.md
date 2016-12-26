Determine if the given object is a Generator

**Exported methods**

- [isGenerator](#isgeneratorobj)
- [isGeneratorLike](#isgeneratorlikeobj)

<br>

## isGenerator(obj)

Determine if the given object is a Generator Function

### Parameters

- _`obj`_ (Object) - Object to examine
- **returns** (Boolean) - Whether or not the object is a Generator Function or not

## Usage

```javascript
import isGenerator from 'vanillajs-helpers/isGenerator';

isGenerator(function *() {}); // -> true
isGenerator(function() {}); // -> false
isGenerator('GeneratorFunction'); // -> false
```

<br><br>

## isGeneratorLike(obj)

Determine if the given object is a Generator(ish) object

### Parameters

- _`obj`_ (Object) - Object to examine
- **returns** (Boolean) - Whether or not the object is like a Generator or not

## Usage

```javascript
import { isGeneratorLike } from 'vanillajs-helpers/isGenerator';

isGeneratorLike(function *() {}); // -> true
isGeneratorLike({ next() {}, throw() {} }); // -> true

isGeneratorLike(function() {}); // -> false
isGeneratorLike('GeneratorFunction'); // -> false
```