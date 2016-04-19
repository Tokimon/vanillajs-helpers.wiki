Methods to select DOM Elements from a selector

## find(selector[, elm[, first]])

Takes a selector and determines the correct method to find matching HTML elements in the DOM.

### Parameters

- _selector_ (String) - CSS query selector to find elements from
- _elm_ (HTMLElement=document) - [optional] The HTML Element from where to start the search
- _first_ (Boolean=false) - [optional] Should the function only return the first or all found Elements
- **returns** (Array<HTMLElement>|HTMLElement|NULL) - The found element(s) or null/empty array

### Usage

Inclusion

```javascript
import find from 'vanillajs-helpers/find';
```

Find elements

```javascript
// Find all
const elements = find('.some-class');
// Find all starting from given element
const elements = find('.some-class', find('#someId', true));
// Find first (returns the element and not an array)
const element = find('.some-class', document, true);
```

<br><br>

## findOne(selector[, elm])

Shortcut function to `find(selector, elm, true)`. Returns the first found element. 

### Parameters

- _selector_ (String) - CSS query selector to find elements from
- _elm_ (HTMLElement=document) - [optional] The HTML Element from where to start the search
- **returns** (HTMLElement|NULL) - The found element or null

### Usage

Inclusion

```javascript
import find from 'vanillajs-helpers/find';
```

Find element

```javascript
// Find one
const element = findOne('.some-class');
// Find one starting from given element
const element = findOne('.some-class', findOne('#someId'));
```