## css(elm[, style])

Get/set the styling of a HTML element

### Parameters
- _elm_ (HTMLElement) - HTML Element to get the style from
- _style_ (Object) - _[optional]_ Styling to set on the element
- **returns** {Object} - Current styling on the element

### Usage
Inclusion

```javascript
import css from 'vanillajs-helpers/css';
```

Get current styling of an element

```javascript
const currentStyling = css(element);
```

Set new style parameters (you can use both css 'dashed-syntax' and 'camelCase' syntax)

```javascript
const updatedStyling = css(element, {width: '10px', fontSize: '10px', 'line-height': '10px'});
```

Get styling of a pseudo element

```javascript
const pseudoElementStyling = css(element, ':before');
```