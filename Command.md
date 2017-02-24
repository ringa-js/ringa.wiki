The Ringa `Command` ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/Command.js)) class is more or less a glorified `function` executor.

Example:

```
import {Command} from 'ringa';

export default class MyCommand extends Command {
  execute(someInjection, $ringaEvent) {
    console.log(`Here's todays happenings: ${someInjection}`);
  }
}
```

One of the biggest advantages of `Command` executors is that they can be extended.