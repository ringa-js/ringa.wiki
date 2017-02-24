The Event Executor (src) dispatches an event on the parent Controller's Bus (or DOM node) and waits for it to complete.

## Simple Event Executor (`string`):

```
controller.addListener('subEvent', () => {console.log('Feeling a little triggered right now...')});
controller.addListener('event', ['subEvent']);
```

## Advanced Event Executor:

Syntax:

**`event(eventType, detail, bus, requireCatch = false, bubbles = true, cancellable = true, event = undefined)`**

```
import {event} from 'ringa';

controller.addListener('subEvent', (message) => {console.log(message)});

controller.addListener('event', [
  event('subEvent', {message: 'So, I'm gonna need you to come in on Saturday...'})
]);

```