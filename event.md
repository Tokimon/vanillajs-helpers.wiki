Collection of event handling methods.

**Note:** These methods are basically just wrappers around the `add-/removeEventListener` methods, with very little extra functionality and thus much shorter than the [eventPlus](eventPlus) script, but enough for most common event handling needs.

### Event handling techniques supported:

- Binding/unbinding of events
- Delegate event binding
- Single fire event
- Trigger events
- Bind multiple events simultaneously

<br>

## Methods

- [on](#onelm-eventnames-delegation-handler)
- [once](#onceelm-eventnames-delegation-handler)
- [off](#offelm-eventnames-handler)
- [trigger](#triggerelm-eventnames-data)
- [domReady](#domreadycb)

<br>

### Include all methods

```javascript
import event from 'vanillajs-helpers/event';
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
import { on } from 'vanillajs-helpers/event';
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
const delegationHandler = on(element, 'click', '.my-class a', (e) => { /* do stuff */ });
// Multiple events
const delegationHandler = on(element, 'click mouseenter mouseleave', '.my-class a', (e) => { /* do stuff */ });
// Removing the delegation handler
off(element, 'click', delegationHandler);
```

<br><br>

## once(elm, eventNames[, delegation], handler)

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
import { off } from 'vanillajs-helpers/event';
```

Removing an event handler

```javascript
// Single event
off(element, 'click', (e) => { /* do stuff */ });
// Multiple events
off(element, 'click mouseenter mouseleave', (e) => { /* do stuff */ });
// Delegation handler
off(element, 'click', delegationHandler);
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
import { trigger } from 'vanillajs-helpers/event';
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
import { domReady } from 'vanillajs-helpers/event';

domReady(() => { /* Do something once document is ready */ });
```