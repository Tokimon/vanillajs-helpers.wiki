## data(elm, dataName[, value])

Get/set the value of a 'data-' attribute on a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to fetch the data from
- _dataName_ (String) - Name of the 'data-' attribute to handle (eg. id -> data-id)
- _value_ (String|Number) - _[optional]_ Value to insert into the 'data-' attribute
- **returns** {String} - Data found in the 'data-' attribute (or the old value if {value} is defined)

### Usage

Inclusion

```javascript
import data from 'vanillajs-helpers/data';
```

Get value of a data attribute

```javascript
const value = data(element, 'name');
// or camelCase
const value = data(element, 'longName');
// or dashed
const value = data(element, 'long-name');
```

Set value of a data attribute

```javascript
const oldValue = data(element, 'name', 'value');
// or camelCase
const oldValue = data(element, 'longName', 'value');
// or dashed
const oldValue = data(element, 'long-name', 'value');
```
