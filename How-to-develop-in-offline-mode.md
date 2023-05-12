If you want to use the development environment offline, you need to follow these steps:

1. In `packages/client/src/registerServiceWorker.ts`, replace the following condition with `true`.

```diff
  if (
-    (process.env.NODE_ENV === 'production' || !isLocalhost) &&
-    'serviceWorker' in navigator &&
-    // @ts-ignore
-    !window.Cypress // This disables the service workder for our e2e tests
+    true
  ) { 

```

Then you need to build the client, so run `yarn build`. This generates a filed called `service-worker.js` into a directory named `build/`. Move or copy that file into `public/`.

In the `service-worker.js` file, you find a list that looks like this:

```
  {
    "url": "index.html",
    "revision": "bdfed2528595165d5c7dee25294b3ba1"
  },
  {
    "url": "manifest.json",
    "revision": "cff0d434e55e7e7fe8aa997b0bdd26e3"
  },
  {
    "url": "static/js/2.5cb7bc17.chunk.js",
    "revision": "04e507d27b86af380a5c5ab7ec17c2f1"
  },
  {
    "url": "static/js/main.d67ace77.chunk.js",
    "revision": "c20d1916e544ba396c72ef0fa995b784"
  },
  {
    "url": "static/js/runtime-main.97e7aa8d.js",
    "revision": "76d364bceda09fa7c06e9bd22e0dd90c"
  }
```

Now take a look at which JS files our app loads in dev mode and replace the js file names in this list with those.


```
  {
    "url": "index.html",
    "revision": "bdfed2528595165d5c7dee25294b3ba1"
  },
  {
    "url": "manifest.json",
    "revision": "cff0d434e55e7e7fe8aa997b0bdd26e3"
  },
  {
    "url": "static/js/bundle.js",
    "revision": "04e507d27b86af380a5c5ab7ec17c2f1"
  },
  {
    "url": "static/js/vendors~main.chunk.js",
    "revision": "c20d1916e544ba396c72ef0fa995b784"
  },
  {
    "url": "static/js/main.chunk.js",
    "revision": "76d364bceda09fa7c06e9bd22e0dd90c"
  }
```

Our offline caching uses the revisions to detect if a file needs to be reloaded. You can keep them as is, but remember that the only way to get your browser to reload them is by clearing the cached workbox files from IndexedDB and unregistering the service worker.

<img width="1183" alt="image" src="https://user-images.githubusercontent.com/1206987/168049320-586b964f-a2d6-48cd-bcc1-730c354d5889.png">

_Clear these items from IndexedDB after you make code changes_

<img width="939" alt="image" src="https://user-images.githubusercontent.com/1206987/168049187-1a653dfe-7078-4c72-acce-aa9e3982c25a.png">

_After that, unregister the service worker (top-right corner)_


Now you should be all set 😊


----------------------------------------------------------current workaround after vite-------------------------------------

1. In `packages/client/src/registerServiceWorker.ts`, replace the following condition with `true`.

```diff
  if (
-    (process.env.NODE_ENV === 'production' || !isLocalhost) &&
-    'serviceWorker' in navigator &&
-    // @ts-ignore
-    !window.Cypress // This disables the service workder for our e2e tests
+    true
  ) { 

```

2. Go to packages/client and change the package.json like this - 
```diff
  
-    "start": "vite --port=3000",
+    "start": "NODE_OPTIONS=--max_old_space_size=8000 vite build --watch",

```
3. Run `yarn dev` from from the root of the folder

4. After the client has been built, go to package/client again and run `yarn gen:sw` and after that `yarn start:prod`

5. _After that, unregister the service worker (top-right corner)_

<img width="939" alt="image" src="https://user-images.githubusercontent.com/1206987/168049187-1a653dfe-7078-4c72-acce-aa9e3982c25a.png">


Now you should be all set 😊