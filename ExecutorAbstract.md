`ExecutorAbstract` ([src](https://github.com/jung-digital/ringa/blob/develop/src/ExecutorAbstract.js)) is the base Class for every executor in Ringa. It provides core functionality of communicating to the parent `Thread` ([src](https://github.com/jung-digital/ringa/blob/develop/src/Thread.js))

By default, `ExecutorAbstract` uses the Controller option timeout to throw an Error if the executor takes too long to resolve.

`ExecutorAbstract` calls the `_execute()` method of its extended Class to trigger the executor.