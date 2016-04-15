## append(elm, insertElm)

Append HTML Element or plain HTML to the end of a given HTML Element

### Parameters

- _elm_ (HTMLElement) - The HTML Element in question
- _insertElm_ (String|HTMLElement) - HTML Element or String to append

### Usage

Inclusion

```javascript
import append from 'vanillajs-helpers/append';
```

Append HTML

```javascript
append(element, '<p>This is inserted after the element</p>');
```

Append HTML Element

```javascript
append(element, document.getElementById('myInsertElement'));
```