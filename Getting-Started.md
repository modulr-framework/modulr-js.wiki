# Including the Modul R file

You can choose from two flavors, the minified or unminified version of the file. They are found on the `js/` folder.

```
js/modulr.js
js/modulr.min.js
```

The latest stable release will always be tagged, found on [[Home]].

# Recommended Folder Structure

When just starting, this is a recommended folder structure for creating a package of your application.

Demo @ [https://github.com/modulr-framework/modulr-js/tree/master/demo/js/basic](https://github.com/modulr-framework/modulr-js/tree/master/demo/js/basic):

![](https://github.com/modulr-framework/modulr-js/blob/master/img/basic-folder-structure.png)

```
basic/
     - app/
         + models/
         + modules/
         - main.js         			   
     - bootstrap.js         
```

Check out the `demo/js/package` for an example of creating multiple packages @ [https://github.com/modulr-framework/modulr-js/tree/master/demo/js/package](https://github.com/modulr-framework/modulr-js/tree/master/demo/js/package):

![](https://github.com/modulr-framework/modulr-js/blob/master/img/multiple-packages-structure.png)

From this demo sample, there are 3 separate packages: `globals`, `plugins`, and `site`.

Also, _packages do not need to be on the same folder level, they can be anywhere_. This is just for demo purposes.
