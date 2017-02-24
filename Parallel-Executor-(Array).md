The Parallel executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/ParallelExecutor.js)) lets you run a set of executors at the same time (similar to [`Promise.all`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)).

```
controller.addListener('doABunchOfThingsFast', [
  () => {console.log('I'm so busy, I'm doing 5 things at once!');},
  [
    100,
    500,
    300,
    50,
    () => {console.log('Checking my phone');}
  ],
  () => {console.log('Whoops, I slept for 500 milliseconds.');}
]);
```