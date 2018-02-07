## Defining Modules

Module definitions in **Modul R** follows [AMDJS](https://github.com/amdjs/amdjs-api/wiki/AMD#api-specification) specifications, but with certain differences (see [Home](Home#differences-from-amdjs)). 

There are 2 ways of defining modules:

**1. Using the generic `Modulr.define` function.**

```js
Modulr.define("[instanceId]:[moduleId]", [dependencyArray], [factory]);
```

* **`instanceId`**
  
  The package `instance` name that this module is a part of.

* **`moduleId`**

  The name of the module in this breakdown: `"[relativeAppPathToFile]/[fileName]"`

  The same principles with AMDJS when naming modules explicitly. 

  **Q:** Why it needs to be explicitly defined?

  **A:** There are no optimizer scripts (like r.js) overhead; and because of the multi-package implementation, `instanceId`'s play an important role in module definitions. 

* **`dependencyArray`**

  The array list of module dependencies

* **`factory`**

  The function instantiated for the module

**2. Using the variable you have instantiated.**

```js
// your bootstrap.js file
// if you made a public variable for the package
var SamplePackage = Modulr.config({
    . . . .
});

// in your module.js file
SamplePackage.define("[moduleId]", [dependencyArray], [factory]);
```

In this method, you do not need to declare the `instanceId` since you are already using the package instance's `define()` method.


## Examples

```js
// bootstrap.js
var SamplePackage = Modulr.config({
    instance:"MyFirstPackage"
    . . .
});

// define with Modulr.define
Modulr.define("MyFirstPackage:modules/foobar", ["jquery"], function(){
    return "Hello Web!";
});

// define with package variable
SamplePackage.define("modules/foobar", ["jquery"], function(){
    return "Hello Web!";
});
```

Check out or run the [Demo](Examples#running-the-demo) for more details.
