## children([elm])

Find the children of a given HTML Element

### Parameters

- _elm_ (HTMLElement) - [default=body] The HTML Element to find children from
- **returns** (Array\<HTMLElement\>) - List of found child HTML Elements

### Usage

Inclusion

```javascript
import children from 'vanillajs-helpers/children';
```

Get children of a HTML Element

```javascript
const elmementChildren = children(element);
```

Looping each child

```javascript
children(element).forEach((child) => { /* do what ever */ });
```