Methods to manipulate class names on a HTML element.

## Methods

- [add](#addelm-classnames)
- [remove](#removeelm-classnames)
- [toggle](#toggleelm-classnames)
- [has](#haselm-classnames)
- [hasAny](#hasanyelm-classnames)

<br>

### Include all methods

```javascript
import className from 'vanillajs-helpers/className';
```

<br><br>

## add(elm, ...classNames)

Adds one or several class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element to add class names to
- _classNames_ (String) - Class names to add (each as an argument)

### Usage

```javascript
import { add as addClass } from 'vanillajs-helpers/className';

// Add a class
addClass(element, 'my-class');
// Add multiple classes
addClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```

<br><br>

## remove(elm, ...classNames)

Removes one or multiple class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element to remove class names from
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import { remove as removeClass } from 'vanillajs-helpers/className';

// Remove a class
removeClass(element, 'my-class');
// Remove multiple classes
removeClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```

<br><br>

## toggle(elm, ...classNames)

Toggles one or multiple class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element to toggle class names from
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import { toggle as toggleClass } from 'vanillajs-helpers/className';

// Remove a class
toggleClass(element, 'my-class');
// Remove multiple classes
toggleClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```

<br><br>

## has(elm, ...classNames)

Test if HTML element has all class names mentioned

### Parameters
- _elm_ (HTMLElement) - HTML Element to check on
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import { has as hasClass } from 'vanillajs-helpers/className';

// Has the class
hasClass(element, 'my-class');
// Has all these classes
hasClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```

<br><br>

## hasAny(elm, ...classNames)

Test if HTML element has one or more of class names mentioned

### Parameters
- _elm_ (HTMLElement) - HTML Element to check on
- _classNames_ (String) - Class names to remove (each as an argument)

### Usage

```javascript
import { hasAny as hasClass } from 'vanillajs-helpers/className';

// Has the class
hasClass(element, 'my-class');
// Has at least one of these classes
hasClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```