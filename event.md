Collection of event handling methods.

**Note:** Since this method make use of cached event handlers an extra `data-eventlistid` attribute will be added to _HTML Elements_, and a `_eventlistid` property will be added to _other objects (like window or document)_

### Event handling techniques supported:

- Binding/unbinding of events
- Delegate event binding/unbinding
- Unbinding one or all handlers of an event
- Unbinding of all event listeners on an element
- Event name spacing
- Single fire event
- Bind multiple events simultaneously

## Methods

- [on](#onelm-eventnames-delegation-handler)
- [one](#oneelm-eventnames-handler)
- [off](#offelm-eventnames-delegation-handler)

## on(elm, eventNames[, delegation], handler)

Bind event handler for one or more event names (space separated).

### Parameters

- _elm_ (HTMLElement) - HTML Element to bind the event to
- _eventNames_ (String) - Space separated string of event names to bind the handler to
- _delegation_ (String) - _[optional]_ Delegation selector
- _handler_ (Function) - Handler to bind
- **returns** (Number) - The number of event listed

### Usage

Inclusion

```javascript
import on from 'vanillajs-helpers/event';
```

Binding an event handler

```javascript
on(element, 'click', (e) => { /* do stuff */ });
```

Binding one event handler to several events

```javascript
on(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```

Binding a delegation event handler

```javascript
on(element, 'click', '.my-class a', (e) => { /* do stuff */ });
```

Binding one delegation event handler to several events

```javascript
on(element, 'click mouseenter mouseleave', '.my-class a', (e) => { /* do stuff */ });
```

## one(elm, eventNames, handler)

Bind an event handler for one or more event names (space separated) that will only trigger once.

### Parameters

- _elm_ (HTMLElement) - HTML Element to bind the event to
- _eventNames_ (String) - Space separated string of event names to bind the handler to
- _delegation_ (String) - _[optional]_ Delegation selector
- _handler_ (Function) - Handler to bind
- **returns** (Number) - The number of event listed

### Usage

Inclusion

```javascript
import { one } from 'vanillajs-helpers/event';
```

_See [`on`](#onelm-eventnames-delegation-handler) for usage examples._


## off(elm[, eventNames[, delegation][, handler]])

Unbinds events (space separated string) for the given element. If no handler function is defined it removes all handlers for the given events. If no event names has been defined it removes all events bound to the element.

**Note:** In order to remove all handlers on the element, all handlers must have been bound via the 'on' method, as it relies on the handler caching.

### Parameters

- _elm_ (HTMLElement) - HTML Element to bind the event to
- _eventNames_ (String) - _[optional]_ Space separated string of event names to unbind the handler from
- _delegation_ (String) - _[optional]_ Delegation selector to unbind
- _handler_ (Function) - _[optional]_ Handler to remove
- **returns** (Number) - The number of events listed

### Usage

Inclusion

```javascript
import { off } from 'vanillajs-helpers/event';
```

Removing an event handler

```javascript
off(element, 'click', (e) => { /* do stuff */ });
```

Removing one event handler to several events

```javascript
off(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```

Removing all event handler on an event

```javascript
off(element, 'click');
```

Removing all event handler on several events

```javascript
off(element, 'click mouseenter mouseleave');
```

Removing all event handlers for all events (including delegates) on the HTML Element

```javascript
off(element);
```

Removing a delegate event handler on an event

```javascript
off(element, 'click', '.my-class a', (e) => { /* do stuff */ });
```

Removing a delegate event handler on several events

```javascript
off(element, 'click mouseenter mouseleave', '.my-class a', (e) => { /* do stuff */ });
```

Removing all delegate event handlers an event

```javascript
off(element, 'click', '.my-class a');
```

Removing all delegate event handlers on several events

```javascript
off(element, 'click mouseenter mouseleave', '.my-class a');
```