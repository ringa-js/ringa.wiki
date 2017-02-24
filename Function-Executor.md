The `function` executor ([src](https://github.com/jung-digital/ringa/blob/develop/src/executors/FunctionExecutor.js)) is probably the easiest executor to set up and the most commonly used, as it looks quite a bit like a standard `Event` handler in your normal front-end Javascript application.

```
controller.addListener('meow', () => {
  console.log('Meow!');
});
```

By itself, the function executor is not too handy. However, it can make doing basic tasks super easy.