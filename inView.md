## inView(elm, threshold)

Determines whether the element is in the area of the viewport or not.

### Parameters

- _elm_ (HTMLElement) - HTML element to test
- _threshold_ (Number) - [default=0] The distance to the edge of the viwport before the element is no longer visible in the viewport area
- **returns** (Boolean|Object) - If the element is in the viewport area it returns true, otherwise it returns an object with indications of where the element is compared to the viewport area.

### Usage

Inclusion

```javascript
import after from 'vanillajs-helpers/after';
```

Is in the viewport area

```javascript
inView(elm) === true; // -> true
```

Is not in the viewport area (below).

```javascript
const viewed = inView(elm);
viewed.aboveView; // -> false
viewed.leftOfView; // -> false
viewed.rightOfView; // -> false
viewed.belowView; // -> true
```