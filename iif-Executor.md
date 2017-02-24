The `iif` executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/IifExecutor.js) and see [Iif explanation](https://en.wikipedia.org/wiki/IIf) on Wikipedia) checks an injectable condition callback function and runs one of two executors based on the truthiness of the return value of the callback.

Syntax:

**```iif(conditionCallback, truthyExecutor, falseyExecutor)```**

`conditionCallback` is injectable, meaning its arguments are inspected and properties are injected that are available to the current scope (`Controller` and `RingaEvent`).

```
import {iif} from 'ringa';

controller.addListener('makeARandomDecision', [
  iif(() => Math.random() < 0.5, stayHome, goOutAndParty)
]);
```

With an injection:

```
import {iif} from 'ringa';

controller.addListener('makeASlightlyLessRandomDecision', [
  iif((threatOfABreakup) => threatOfABreakup > 0.9, stayHome, goOutAndParty)
]);
```