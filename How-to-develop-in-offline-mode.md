If you want to use the development environment offline, you need to follow these steps:

1. In `packages/client/vite.config.js`, replace the following condition with `true`.

```diff

    devOptions: {
-       enabled: false,
        type: 'module',
        navigateFallback: 'index.html'
      }
    devOptions: {
+       enabled: true,
        type: 'module',
        navigateFallback: 'index.html'
      }


```

Now you should be all set 😊