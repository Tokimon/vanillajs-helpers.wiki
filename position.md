## position([elm])

Finds the current position of a HTML Element or window.

### Parameters

- _elm_ (HTMLElement) - [default=window] The HTML element (or window) to find the position ofdocument
- **returns** (Object) - Object describing the position of an element
  - _.top_ (Number) - The distance from the top relative to the document.
  - _.left_ (Number) - The distance from the left relative to the document.
  - _.right_ (Number) - The distance from the right relative to the document.
  - _.bottom_ (Number) - The distance from the bottom relative to the document.
  - _.parent_ (Object) - Same information (top, left, right, bottom), but relative to the offset parent.
  - _.viewport_ (Object) - Same information (top, left, right, bottom), but relative to the viewport area.

## Usage

inclusion

```javascript
import position from 'vanillajs-helpers/position';
```

Position of the window

```javascript
position();
// or
position(window);
```

Position of a HTML element

```javascript
const pos = position(element);

// Relative to the document
pos.top;

// Relative to the offset parent
pos.parent.top;

// Relative to the viewport area
pos.viewport.top;
```