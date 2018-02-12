## Requiring Modules

Require is pretty straight-forward, nothing different from AMDJS/RequireJS.

**As of [`v1.3.0`](https://github.com/modulr-framework/modulr-js/wiki/Release-Notes), this is now available:**

```js
// factory as a then() method, rather than a 2nd argument
Modulr.require([dependencyArray]).then([factory]);
```

```js
// using Modulr.require
Modulr.require([dependencyArray], [factory]);

// using package variable
MyPackage.require([dependencyArray], [factory]);
```

* **`dependencyArray`**

  The array list of modules dependencies

* **`factory`**

  **(optional)** The callback function to run

Check out or run the [Demo](Examples#running-the-demo) for more details.