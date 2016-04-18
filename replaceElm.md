## replaceElm(elm, insertElm)

Replace a given HTML Element with another HTML Element or plain HTML string

### Parameters

- _elm_ (HTMLElement) - The HTML Element to replace
- _replacement_ (HTMLElement|String) - HTML Element or plain HTML string to replace `elm`

### Usage

```javascript
import replaceElm from 'vanillajs-helpers/replaceElm';

// Replace with HTML element
replaceElm(element, document.querySelector('.replacement'));

// Replace with HTML string
replaceElm(element, '<div class="replacement"></div>');
```