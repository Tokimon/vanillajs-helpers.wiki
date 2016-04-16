## htmlToDom(html)

Convert HTML into DOM node(s)

### Parameters

- _html_ (String) - HTML string to transform into nodes
- **returns** (Array\<HTMLElement\>) - HTML Elements that the HTML represented

### Usage

Inclusion

```javascript
import htmlToDom from 'vanillajs-helpers/htmlToDom';

htmlToDom('<p><a href="#"><span>Convert to DOM nodes</span></a></p>')
```