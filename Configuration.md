## Configuration options

### `instance`

**(required)** The unique identifier of your application package. This is what you will define in other package configs to import your application.

```js
// requirement: string; alphanumeric; 
// special characters allowed: underscores (_), dashes (-), and dots (.) only
instance: "ex.ample"
```

### `baseDomain`
  
**(optional)** The domain for your js files. This is useful for CDN hosted assets. When not defined, it is relative to what domain your page is.

```js
// requirement: valid url prefix
baseDomain: "//cdn.mysite.com/"
```

### `baseUrl`

**(required)** The base path of your package. This is the base folder of where all the necessary js files are located. Useful if your application is in levels-deep of folder path

```js
// requirement: valid path
baseUrl: "/projects/amd/packages/deep/levels/"
```

### `paths`

**(optional)** Shortcuts to paths in a package. Useful when the folder paths gets too long. 

_Note_ that shortcuts are only used for dependency references and not for defining the id of a module.

```js
// recommendation: to avoid unwanted override,
// prefix your path declarations with a special character.
// In this example, an @ character
paths: {
    "@mods": "/path/to/my/modules/from/baseUrl/too-long/modules"
    "@global-mods": "/projects/amd/packages/globals/app/modules",
}
```

### `shim`

**(optional)** Defining non-amd scripts for use in the package.

Similar to RequireJS, but you don't need to define a separate path for a shim. You can simply define the source reference to the file you shim.

```js
shim: {
    // shim urls not in your asset folder
    "jquery": {
        src: "//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js",
        exports: "jQuery"
    },
    // dependency
    "jquery.cookie": {
        deps: ["jquery"],
        src: "//cdnjs.cloudflare.com/ajax/libs/jquery-cookie/1.4.1/jquery.cookie.min.js",
        exports: "jQuery.cookie"
    },
    // shim files on the same domain host
    {
        deps: ["jquery"],
        src: "/mystatic/assets/js/jquery/plugin/awesome.js",
        exports: "jQuery.fn.awesome"
    }
}
```

**Q:** What if multiple packages will use the same file?

**A:** Only one instance of the shimmed file is loaded. Once the file is loaded, it will be used by all the other packages. And in an event where multiple bootstraps are executing while the file is still loading, a queue will handle the subsequent requests.

### `preProcess`

**(optional)** Execute code prior to running the instance. This is useful for running asynchronous executions before using the instance.

```js
preProcess: function(instance, done) {
    // do some async code here

    // must execute done function argument to continue instance instantiation
    done();
}
```

### `packages`

**(optional)** Define other **Modul R** packages by referencing their bootstrap files.

```js
// format: "<instanceId>": "<bootstrapUrl>"
// the package id must be the imported package's instance name
packages: {
    "plugins": "/projects/amd/packages/plugins/bootstrap.js",
    "globals": "/projects/amd/packages/globals/bootstrap.js"
}
```

**Q:** Why can't I just name the instanceId something else?

**A:** That is what **Modul R** uses to check the list of packages, to verify that the imported package has been initialized.

***

**Q:** What if the package is imported on multiple bootstraps

**A:** It will only get loaded once. The same concept with shim, or with any externally loaded scripts for that matter, a queue is created to ensure that there is no redundancy in loading the same file.

***

**Q:** What if the `bootstrap.js` of an imported file is already part of an optimized/aggregated file that is on the page already?

**A:** **Modul R** will not load the `bootstrap.js` files of imported packages that have been instantiated already.

### `masterFile`

***NOTE:*** as of **[v0.6.2](Release v0.6.2)**, a `masterFile` property has been added to define package bootstraps in one location.

```js
// bootstrap.js
{
    masterFile: "/path/to/master.js",
    packages: ["site", "globals", "plugins"]
}
```

```js
// master.js file
Modulr.loadPackageList({
    "site": "/app/site/bootstrap.js",
    "globals": "/app/globals/bootstrap.js",
    "plugins": "/app/plugins/bootstrap.js"
});
```

**Q:** Can we still use the old method?

**A:** Yes you still can. In fact, you can combine the master setup bootstraps, with non-master bootstraps:

```js
{
    masterFile: "/path/to/master.js",
    packages: [
        "site",
        "globals",
        "plugins",
        {
            "package_foo": "/path/too/package_foo/bootstrap.js",
            "package.bar": "/path/too/package.bar/bootstrap.js"
        }
        
    ]
}
```

***

**Q:** Is there a way to check what the mapping of the package paths are from the browser?

**A:** Yes, via: `Modulr.getPackageListInfo()`.


### `cacheParam`
  
**(optional)** Add browser cache busting string to all your application script requests. This can either be a `string` or a `boolean` **true**

```js
cacheParam: true
// adds: foobar.js?12345

cacheParam: "_bs"
// adds: foobar.js?_bs=12345
```

**Q:** Can you load `shim` files without the cache string?

**A:** Yes, set `noCacheString` to **true**.

```js
shim: {
    // jquery 1.11.2 @ google cdn
    "jquery": {
        src: "//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js",
        exports: "jQuery",
        noCacheString: true // don't add browser cache query string
     }
     ...
}
```


## Example

So a full example of all the configurations combined will look like:

```js

// instantiate my "ex.ample" package
var sample = Modulr.config({
    // the unique instanceId for this package
    instance: "ex.ample",
    // base domain where my js files are coming from
    baseDomain: "//cdn.mysite.com/",
    // base path to my application
    baseUrl: "/projects/amd/packages/deep/levels/",
    // import these packages
    packages: {
        "plugins": "/projects/amd/packages/plugins/bootstrap.js",
        "globals": "/projects/amd/packages/globals/bootstrap.js"
    }
    // some shorthands to access long paths
    paths: {
        "@global-mods": "/projects/amd/packages/globals/app/modules",
        "@global-views": "/projects/amd/packages/globals/app/views"
    },
    // non-amd files
    shim: {
        // jquery 1.11.2 @ google cdn
        "jquery": {
            src: "//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js",
            exports: "jQuery",
            noCacheString: true // don't add browser cache query string
        },
        // jquery cookie @ cloudflare cdn
        "jquery.cookie": {
            deps: ["jquery"],
            src: "//cdnjs.cloudflare.com/ajax/libs/jquery-cookie/1.4.1/jquery.cookie.min.js",
            exports: "jQuery.cookie"
        },
        // an awesome jquery plugin!
        {
            deps: ["jquery"],
            src: "/mystatic/assets/js/jquery/plugin/awesome.js",
            exports: "jQuery.fn.awesome"
        }
    },
    cacheParam: true
});
```
