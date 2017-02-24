The Parallel executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/ParallelExecutor.js)) lets you run a set of executors at the same time (similar to [`Promise.all`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)).

*Note: this example uses the Sleep executor.*

```
controller.addListener('doABunchOfThingsFast', [
  () => {console.log('I'm so busy, I'm doing 5 things at once!');},
  [ // This second layered array indicates the contained executors are to be run at the same time
    100,
    1000,  // This one will complete last
    300,
    50,
    1
  ],
  () => {console.log('Whoops, I fell asleep for a second.');}
]);
```