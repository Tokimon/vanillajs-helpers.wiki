## addClass(elm, ...classNames)

Adds one or several class names to a HTML Element.

### Parameters
- _elm_ (HTMLElement) - HTML Element in question
- _classNames_ (String) - Class names to add (each as an argument)

### Usage

Inclusion

```javascript
import addClass from 'vanillajs-helpers/addClass';
```

Add a single class

```javascript
addClass(element, 'my-class');
```

To add several classes

```javascript
addClass(element, 'my-class', 'my-second-class', 'my-nth-class');
```