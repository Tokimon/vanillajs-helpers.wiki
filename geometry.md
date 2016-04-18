The various geometry information methods.

## Methods

- [viewport](#viewport)

<br>

### Include all methods

```javascript
import geometry from 'vanillajs-helpers/geometry';
```

<br><br>

## viewport

The HTML element determined as the viewport element

### Usage

```javascript
import { viewport } from 'vanillajs-helpers/geometry';

viewport.tagName; // Normally 'html' but in quirks mode it is 'body'
```

<br><br>

## size([elm])

Finds the size of a HTML Element or window.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the size of
- **returns** (Object) - Object describing the various sizes of an element
  - _.width/.height_ (Number) - The width and height of the element including the border. For the viewport this will represent the width and height of the view area. For window it is the outer size of the window.
  - _.innerWidth/.innerHeight_ (Number) - The width and height of the element without the border. For the viewport this will represent the width and height of the document. For window it is the inner size of the window (viewport area size).
  - _.contentWidth/.contentHeight_ (Number) - The width and height of the content of the element. For window this represents the viewport content size.

## Usage

```javascript
import { size } from 'vanillajs-helpers/geometry';

// The viewport size
size();
// or
size(viewport);

// The window size
size(window);

// A HTML element size
size(element);
```

<br><br>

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

<br><br>

## position([elm[, relative]])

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
import { position } from 'vanillajs-helpers/geometry';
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

<br><br>

## geometry([elm[, relative]])

Combines all geometry information into one object.

### Parameters

- _elm_ (HTMLElement) - [default=viewport] The HTML element (or window) to find the information of
- **returns** (Object) - Object describing the scrolling, position and size of the element
  - _.scroll_ (Object) - The scroll information.
  - _.position_ (Number) - The position information.
  - _.(inner|content)(width|height)_ (Number) - The size information.

## Usage

```javascript
import geometry from 'vanillajs-helpers/geometry';

// Information about the viewport
geometry();

// Information about the window
geometry(window);

// Information about a HTML element
geometry(element);
```
