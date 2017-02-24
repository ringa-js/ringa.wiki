The `iif` executor (see Iif explanation on Wikipedia) checks an injectable condition callback function and runs one of two executors based on the truthiness of the return value of the callback.

Syntax:

```iif(conditionCallback, truthyExecutor, falseyExecutor)```

`conditionCallback` is injectable, meaning its arguments are inspected and properties are injected that are available to the current scope (`Controller` and `RingaEvent`).

```
import {iif} from 'ringa';

controller.addListener('makeARandomDecision', [
  iif(() => Math.random() < 0.5, stayHome, goOutAndParty)
]);
```