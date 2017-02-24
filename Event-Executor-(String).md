The Event Executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/EventExecutor.js)) dispatches a `RingaEvent` on the parent Controller's Bus (or DOM node) and waits for it to complete.

## Simple Event Executor (`string`):

```
controller.addListener('subEvent', () => {console.log('Feeling a little triggered right now...')});
controller.addListener('event', ['subEvent']);
```

## Advanced Event Executor:

By default, a simple `string` will create an `EventExecutor` instance that creates and dispatches a new `RingaEvent` every time it is executed. In addition, all details on the current `RingaEvent` will be passed to the new event that is dispatched.

However, you may want to add new properties (or override current ones) on the `RingaEvent::detail`, or adjust whether it is bubbling etc. To do so, you can use the `event()` wrapper provided by Ringa:

Syntax:

**`event(eventType, detail, bus, requireCatch = false, bubbles = true, cancellable = true, event = undefined)`**

```
import {event} from 'ringa';

controller.addListener('subEvent', (message) => {console.log(message)});

controller.addListener('event', [
  event('subEvent', {message: 'So, I'm gonna need you to come in on Saturday...'})
]);

```