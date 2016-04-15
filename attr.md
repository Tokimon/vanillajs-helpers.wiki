## attr(elm, attrName[, value])

Get/set the value of an attribute on a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to fetch the attribute from
- _attrName_ (String) - Name of the attribute to handle
- _value_ (String|Number) - _[optional]_ Value to insert into the attribute
- **returns** (String) - Data found in the attribute (the old value if [value] is defined)

### Usage

Inclusion

```javascript
import attr from 'vanillajs-helpers/attr';
```

Get attribute value

```javascript
const title = attr(element, 'title');
```

Set attribute value

```javascript
const oldTitle = attr(element, 'title', 'my new title');
```