# Release Notes

Documenting official stable release builds here.    

- **v2.0.3**
  - Add `preProcess` configuration - for use when you need to execute a general code prior to using the instance
  - [changelog](https://github.com/modulr-framework/modulr-js/commit/f0ad9b6ef54686e54673805e57127857fbd51a4d)

- **v2.0.2**
  - Adding an alternative version for use on private variable scoping applications instead of attaching to the window scope [changelog](https://github.com/modulr-framework/modulr-js/commit/69e8eb4bd96c3a5b6292df30773682d217ccbb12)

- **v2.0.1**
  - release date: 0716/2018
  - removed `setMasterLoaded()`
  - using window.load instead of document.ready for ready state
  - added api method `loadScript()` [documentation](https://github.com/modulr-framework/modulr-js/wiki/Helpers#modulrloadscript)

- **v1.3.0**
  - release date: 02/12/2018
  - added: `.then()` method for `require()`
  - documentation: [noted at Modulr.define documentation](https://github.com/modulr-framework/modulr-js/wiki/Require)

- **v1.2.5**
  - release date: 11/28/2017
  - enhancement: custom execution
  - documentation: [`Modulr. setExecuteListener()`](https://github.com/modulr-framework/modulr-js/wiki/Helpers#modulrsetexecutelistener)

- **v1.2.4**
  - release date: 09/07/2017
  - enhancement: Set custom global cache conditions
  - wiki documentation @ [`Modulr.setGlobalCacheCond()`](https://github.com/modulr-framework/modulr-js/wiki/Helpers#modulrsetglobalcachecond)
  -   
- **v1.2.3**
  - never made it to an official master release. was used to test [`Modulr.setGlobalCacheCond()`](https://github.com/modulr-framework/modulr-js/wiki/Helpers#modulrsetglobalcachecond) and was quickly patched for updates at `v1.2.4`

- **v1.2.2**
  - release date: 02/28/2017
  - update: Allow for multiple `masterFile` [#51](https://github.com/mitzerh/modulr-js/pull/51)
  - enhancement: Set a global Parameter variable: [#46](https://github.com/mitzerh/modulr-js/pull/46), [#52](https://github.com/mitzerh/modulr-js/pull/52)
  - wiki documentation @ [`Modulr.setGlobalCacheParam()`](//github.com/modulr-framework/modulr-js/wiki/Helpers#modulrsetglobalcacheparamstring_value)
  - wiki documentation @ [`Modulr.getGlobalCacheParam()`](//github.com/modulr-framework/modulr-js/wiki/Helpers#modulrgetglobalcacheparam)

- **v1.2.1**
  - release date: 02/22/2017
  - update: **loadPackageList()** Instance function @ [#47](//github.com/mitzerh/modulr-js/pull/47)
  - update: return require argument to **loadPackageList()** callback [#48](//github.com/mitzerh/modulr-js/pull/48)
  - hotfix: Instances have **loadPackage()** [#49](//github.com/mitzerh/modulr-js/pull/48)
  - [Documentation @ Helper](//github.com/modulr-framework/modulr-js/wiki/Helpers#instanceloadpackagepackages-callback)
- **v1.2.0**
  - release date: 02/14/2017
  - instantiating already defined packages will no longer throw an error, but will just return the package, ignoring any config changes @ [#44](//github.com/mitzerh/modulr-js/pull/44)
  - Fix: shim exports object traversing @ [#45](//github.com/mitzerh/modulr-js/pull/45)

- **v1.1.0**
  - release date: 07/06/2016
  - enhancement: [Add browser cache buster string](https://github.com/mitzerh/modulr-js/issues/43)
  - wiki documentation @ [`cacheParam`](https://github.com/modulr-framework/modulr-js/wiki/Configuration#cacheparam)

- **v1.0.0**
  - release date: 07/06/2016
  - from stable `v0.6.3.1` build
  - **deprecated**: `v0.7` project: add page-level call for modules.
  - minor update: remove log warning if package is not in master file

After more than a year since first production release and application in a high traffic site, the latest build can be marked as an official version 1.0 release.

---

- **v0.7.1.1 / v0.6.3.1**
  - release date: 07/06/2016
  - bugfix: [Pull Request #37](https://github.com/mitzerh/modulr-js/pull/37)

- **v0.7.1 / v0.6.2**
  - release date: 01/26/2016
  - minor release for both ***development*** and ***stable*** version
  - add option to still include packages that are not in the `masterFile` by defining an object key-value pair.

  ```js
  packages: [
    "package-in-masterFile",
    { "package-not-in-masterFile": "/path/to/package/bootstrap.js" }
  ]
  ```

- **[v0.7.0](Release v0.7.0)**
  - **DISCONTINUED DEVELOPMENT**
  - release date: 11/10/2015
  - **development:** add page-level call for modules *(documentation to follow)*

***

- **[v0.6.1](Release v0.6.1)**
  - release date: 09/08/2015
  - add `masterFile` to config properties to access package bootstrap files in one location

***

- **[v0.5.8](Release v0.5.8)**  
  - release date: 02/23/2015
  - First production release version
