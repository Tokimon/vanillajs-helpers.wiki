## scroll([elm])

Finds the current position of a HTML Element or window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the scroll position of
- **returns** (Object) - Object describing the position of an element
  - _.top_ (Number) - The distance scrolled from the top.
  - _.maxTop_ (Number) - Max distance to scroll from the top.
  - _.left_ (Number) - The distance scrolled from the left.
  - _.maxLeft_ (Number) - Max distance to scroll from the left.

## Usage

```javascript
import { scroll } from 'vanillajs-helpers/geometry';

// The viewport scroll position
position();
// or
position(viewport);

// A HTML element scroll position
position(element);
```