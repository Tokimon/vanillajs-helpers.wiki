## prepend(elm, insertElm)

Append HTML Element or plain HTML to the beginning of a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element to prepend into
- _insertElm_ (String|HTMLElement) - HTML Element or String to prepend

### Usage

```javascript
import append from 'vanillajs-helpers/append';

// Prepend HTML
append(element, '<p>This is inserted after the element</p>');

// Prepend HTML Element
append(element, document.getElementById('myInsertElement'));
```