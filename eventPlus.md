Collection of event handling methods.

**Note:** Since this method make use of cached event handlers an extra `data-eventlistid` attribute will be added to _HTML Elements_, and a `_eventlistid` property will be added to _other objects (like window or document)_

### Event handling techniques supported:

- Binding/unbinding of events
- Delegate event binding/unbinding
- Remove one or all handlers of an event
- Remove all event listeners on an element
- Event namespacing
- Single fire event
- Trigger events
- Bind multiple events simultaneously

<br>

## Methods

- [on](#onelm-eventnames-delegation-handler)
- [once](#onceelm-eventnames-handler)
- [off](#offelm-eventnames-delegation-handler)
- [trigger](#triggerelm-eventnames-data)
- [domReady](#domreadycb)
- [getEvents](#geteventselm)
- [eventListId](#eventlistidelm)

<br>

### Include all methods

```javascript
import event from 'vanillajs-helpers/eventPlus';
```

<br>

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
import { on } from 'vanillajs-helpers/eventPlus';
```

Binding an event handler

```javascript
// Single event
on(element, 'click', (e) => { /* do stuff */ });
// Multiple events
on(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```

Binding a delegation event handler

```javascript
// Single event
on(element, 'click', '.my-class a', (e) => { /* do stuff */ });
// Multiple events
on(element, 'click mouseenter mouseleave', '.my-class a', (e) => { /* do stuff */ });
```

<br><br>

## once(elm, eventNames, handler)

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
import { one } from 'vanillajs-helpers/eventPlus';
```

_Same usage as [`on`](#onelm-eventnames-delegation-handler)_

<br><br>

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
import { off } from 'vanillajs-helpers/eventPlus';
```

Removing an event handler

```javascript
// Single event
off(element, 'click', (e) => { /* do stuff */ });
// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
```

Removing all event handlers

```javascript
// Single event
off(element, 'click');
// Multiple events
off(element, 'click mouseenter mouseleave');
```

Removing all event handlers for all events (including delegates) on the HTML Element

```javascript
off(element);
```

Removing a delegate event handler

```javascript
// Single event
off(element, 'click', '.my-class a', (e) => { /* do stuff */ });
// Multiple events
off(element, 'click mouseenter mouseleave', '.my-class a', (e) => { /* do stuff */ });
```

Removing all delegate event handlers

```javascript
// Single event
off(element, 'click', '.my-class a');
// Multiple events
off(element, 'click mouseenter mouseleave', '.my-class a');
```

<br><br>

## trigger(elm, eventNames, data)

Trigger event handlers for one or more event names (space separated) with optional extra data

### Parameters

- _elm_ (HTMLElement) - HTML Element to trigger the event from
- _eventNames_ (String) - Space separated string of event names to trigger
- _data_ (Object) - Extra data to add to the triggered event
- **returns** (Number) - The number of events listed

### Usage

Inclusion

```javascript
import { trigger } from 'vanillajs-helpers/eventPlus';
```

Triggering events

```javascript
// Single event
trigger(element, 'click');
// Multiple events
trigger(element, 'click mouseenter mouseleave');
```

Triggering event with extra data (retrieved on `e.detail`)

```javascript
// Single event
trigger(element, 'click', { some: 'data' });
// Multiple events
trigger(element, 'click mouseenter mouseleave', { some: 'data' });
```

<br><br>

## domReady(cb)

Helper function that executes a given function once the document has finished loading

### Parameters

- _cb_ (Function) - Function to execute once the document has finished loading

### Usage

```javascript
import { domReady } from 'vanillajs-helpers/eventPlus';

domReady(() => { /* Do something once document is ready */ });
```

<br><br>

## getEvents(elm)

Helper function to find all bound events on a HTML element

**Note:** Found from custom cache that only works if the handlers have been bound via the `on` method

### Parameters

- _elm_ (HTMLElement) - HTML Element events are bound to
- **returns** (Object) - Object containing all events bound to the element

### Usage

```javascript
import { getEvents } from 'vanillajs-helpers/eventPlus';

const events = getEvents(element);

// would produce something like:
// {
//   click: {
//     handlers: [...]
//     delegates: [...]
//   }
// }
```

<br><br>

## eventListId(elm)

Helper function to get the `eventlistid` from a HTML Element

### Parameters

- _elm_ (HTMLElement) - HTML Element to get the ID from
- **returns** (String) - The elements event binding ID

### Usage

```javascript
import { eventListId } from 'vanillajs-helpers/eventPlus';

const id = eventListId(element);
```