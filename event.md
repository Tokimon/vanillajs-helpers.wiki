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

Binding event

```javascript
on();
```


