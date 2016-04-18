Methods for determining the type of an object.

## objectType(obj)

Returns the type of the object as a string.

### Parameters

- _obj_ (Object) - The object to test
- **returns** (String) - The name of the object type

### Usage

```javascript
import { objectType } from 'vanillajs-helpers/objectType';

objectType('string'); // -> 'string'
objectType(123); // -> 'number'
// etc.
```

<br><br>

## isString(obj)

Indicates whether the object is a string or not

### Parameters

- _obj_ (Object) - The object to test
- **returns** (Boolean) - Is the object a string or not

### Usage

```javascript
import { isString } from 'vanillajs-helpers/objectType';

isString('string'); // -> true
```

<br><br>

## isString(obj)

Indicates whether the object is an array or not

### Parameters

- _obj_ (Object) - The object to test
- **returns** (Boolean) - Is the object an array or not

### Usage

```javascript
import { isArray } from 'vanillajs-helpers/objectType';

isArray([]); // -> true
```

<br><br>

## isFunction(obj)

Indicates whether the object is a function or not

### Parameters

- _obj_ (Object) - The object to test
- **returns** (Boolean) - Is the object a function or not

### Usage

```javascript
import { isFunction } from 'vanillajs-helpers/objectType';

isFunction(function() {}); // -> true
```