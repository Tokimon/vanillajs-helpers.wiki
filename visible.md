## visible(elm)

Test if a given HTML element is visibile (as in viewable) for the user.

**Note:** Important distinction from 'hidden' is that this test for collapsed and opaque elements as well, as those wouldn't be visible for the user.

### Parameters

- _elm_ (HTMLElement) - HTML element to test
- **returns** (Boolean) - Is the element visible for the user

### Usage

```javascript
import visible from 'vanillajs-helpers/visible';

visible(element); // -> false
```