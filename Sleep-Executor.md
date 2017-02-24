The Sleep executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/SleepExecutor.js)) does nothing but wait the provided millisecond before continuing to the next executor.

```
controller.addListener('countdown', [
  () => console.log('3'),
  100,
  () => console.log('2'),
  100,
  () => console.log('1')
]);
```