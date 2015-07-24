## Build Plugins in Isobuild

Meteor packages can provide build plugins - programs that integrate with the
build tool Isobuild used to compile and bundle your application.

Starting with Meteor 1.2, the API used to plug into the build process is called
"Build Plugins". There are 3 phases when a package's plugin can run: linting,
compilation and minification. Here is an overview of operations Isobuild
performs on the application and packages source:

1. Gather source files from the app folder or read `package.js` file for a
  package.
2. Lint all source files and print the linting warnings.
3. Compile the source files like CoffeeScript, ES6, Less or Templates to plain
  JavaScript and CSS.
4. Link the JavaScript files: wrap them into closures and provide necessary
  package imports.
5. Minify JavaScript and CSS files. Can also include concatenation of all files.

Build plugins fill the phases 2, 3 and 5.

Usually build plugins implement a class that is given a list of files to
process. Commonly, such files have the following methods:

 - `getContentsAsBuffer` - Returns the full contents of the file as a buffer.
 - `getContentsAsString` - Returns the full contents of the file as a string.
 - `getPackageName` - Returns the name of the package or `null` if the file is not in a package.
 - `getPathInPackage` - Returns the relative path of file to the package or app root directory. The returned path always uses forward slashes.
 - `getSourceHash` - Returns a hash string for the file that can be used to implement caching.
 - `getArch` - Returns the architecture that is targeted while processing this file.
 - `getBasename` - Returns the filename of the file.
 - `getDirname` - Returns the directory path relative to the package or app root. The returned path always uses forward slashes.
 - `error` - Call this method to raise a compilation or linting error for the file.

## Linters

Linters are programs that check the code for undeclared variables or find code
that doesn't correspond to certain style guidelines. Some of the popular
examples of linters are [JSHint](http://jshint.com/about/) and
[ESLint](http://eslint.org/). Some of the non-JavaScript linter examples include
[CoffeeLint](http://www.coffeelint.org/) for CoffeeScript and
[CSSLint](http://csslint.net/) for CSS.

To register a linter build plugin in your package, you need to do a couple of
things in your `package.js`:
- depend on the `isobuild:linter-plugin@1.0.0` package
- register a build plugin: `Package.registerBuildPlugin({name, sources, ... });`
  (see [docs](http://docs.meteor.com/#/full/Package-registerBuildPlugin))

In your build plugin sources, register a Linter Plugin: provide details such as
a name, list of extensions and filenames the plugin will handle and a factory
function that returns an instance of a linter class. Ex.:

```javascript
Plugin.registerLinter({
  extensions: ["js"],
  filenames: [".linterrc"]
}, function () {
  var linter = new MyLinter();
  return linter;
});
```

In this example, we register a linter that runs on all `js` files and also reads
a file named `.linterrc` to get a configuration.

The `MyLinter` class should now implement the `processFilesForPackage`
method. The method should accept two arguments: a list of files and an options
object.

```javascript
function MyLinter() {}
MyLinter.prototype.processFilesForPackage = function (files, options) {
  var globals = options.globals;

  files.forEach(function (file) {
    // lint the file
    var lint = lintFile(file.getContentsAsString());
    if (lint) {
      // if there are linting errors, output them
      file.error({
        message: lint.text,
        column: lint.column,
        line: lint.line
      });
    }
  });
}
```

The globals are passed in the options object so that the linters can omit the
warnings about the package imports that look like global variables.

Each file in the list is an object that has all the methods provided by all
build plugins, described above.

See an example of a linting plugin implemented in Core: [jshint](https://github.com/meteor/meteor/tree/devel/packages/jshint).


## Compilers

Compilers are programs that take the source files and output JavaScript or
CSS. They also can output parts of HTML that is added to the `<head>` tag and
static assets. Examples for the compiler plugins are: CoffeeScript, Babel.js,
JSX compilers, Jade templating compiler and others.

To register a compiler plugin in your package, you need to do the following in
your `package.js` file:
- depend on the `isobuild:compiler-plugin@1.0.0` package
- register a build plugin: `Package.registerBuildPlugin({name, sources, ... });`
  (see [docs](http://docs.meteor.com/#/full/Package-registerBuildPlugin))

In your build plugin source, register a Compiler Plugin: similar to other types
of build plugins, provide the details, extensions and filenames and a factory
function that returns an instance of the compiler. Ex.:

```javascript
Plugin.registerCompiler({
  extensions: ["jade", "tpl.jade"],
  filenames: []
}, function () {
  var compiler  = new JadeCompiler();
  return compiler;
});
```

The compiler class must implement the `processFilesForTarget` method that is
given the source files for a target (server or client part of the package/app).

```javascript
function JadeCompiler() {}
JadeCompiler.prototype.processFilesForTarget = function (files) {
  files.forEach(function (file) {
    // process and add the output
    var output = compileJade(file.getContentsAsString());
    file.addJavaScript({ data: output, path: file.getPathInPackage() + '.js' });
  });
};
```

Besides the common methods available on the input files' class, the following
methods are available:

 - `getExtension` - Returns the extension that matched the compiler plugin. The
   longest prefix is preferred.
 - `getDeclaredExports` - Returns a list of symbols declared as exports in this
   target. The result of `api.export('symbol')` calls in target's control file
   such as package.js.
 - `getDisplayPath` Returns a relative path that can be used to form error
 messages or other display properties. Can be used as an input to a source map.
 - `addStlyesheet` - Web targets only. Add a stylesheet to the document. Not
   available for linter build plugins.
 - `addJavaScript` - Add JavaScript code. The code added will only see the
   namespaces imported by this package as runtime dependencies using
   ['api.use'](#PackageAPI-use). If the file being compiled was added with the
   bare flag, the resulting JavaScript won't be wrapped in a closure.
 - `addAsset` - Add a file to serve as-is to the browser or to include on the
   browser, depending on the target. On the web, it will be served at the exact
   path requested. For server targets, it can be retrieved using
   `Assets.getText` or `Assets.getBinary`.
 - `addHtml` - Works in web targets only. Add markup to the `head` or `body`
   section of the document.

Meteor implements a couple of compilers as Core packages, good examples would be
the
[Blaze templating](https://github.com/meteor/meteor/tree/devel/packages/templating)
package and the
[EcmaScript](https://github.com/meteor/meteor/tree/devel/packages/ecmascript)
package (compiles ES6/7 to JavaScript that can run in the browsers).

## Minifiers

Minifiers run last after the sources has been compiled and JavaScript code has
been linked. Minifiers are only ran for the client programs (`web.browser` and
`web.cordova`).

There are two types of minifiers one can add: a minifier processing JavaScript
(registered extensions: `['js']`) and a minifier processing CSS (extensions:
`['css']`).

To register a minifier plugin in your package, add the following in your
`package.js` file:
- depend on `isobuild:minifier-plugin@1.0.0` package
- register a build plugin: `Package.registerBuildPlugin({name, sources, ... });`
  (see [docs](http://docs.meteor.com/#/full/Package-registerBuildPlugin))

In your build plugin source, register a Minifier Plugin. Similar to Linter and
Compiler plugin, specify the interested extensions (`css` or `js`). The factory
function returns an instance of the minifier class.

```javascript
Plugin.registerMinifier({
  extensions: ["js"],
  filenames: []
}, function () {
  var minifier  = new UglifyJsMinifier();
  return minifier;
});
```

The minifier class must implement the method `processFilesForBundle`. The first
argument is a list of processed files and the options object specifies if the
minifier is ran in production mode or development mode.

```javascript
function UglifyJsMinifier() {}
UglifyJsMinifier.prototype.processFileForBundle = function (files, options) {
var minifyMode = options.minifiyMode;
  if (minifyMode === 'development') {
    // don't minify in development
    files.forEach(function (file) {
      file.addJavaScript({
        data: file.getContentsAsBuffer(),
        sourceMap: file.getSourceMap(),
        path: file.getPathInBundle()
      });
    });

    return;
  }

  // in production mode minifiy:
  files.forEach(function (file) {
    file.addJavaScript({
      data: uglifyjs.minify(file.getContentsAsBuffer()),
      path: file.getPathInBundle()
    });
  });
}
```

In this example, we re-add the same files in the development mode to avoid
unnecessary work and then we minify the files in production mode.

Besides the common input files' methods, these methods are available:
- getPathInBundle - returns a path of the processed file in the bundle.
- getSourceMap - returns the source-map for the processed file if there is such.
- addJavaScript - same as compilers
- addStylesheet - same as compilers

Right now, Meteor Core ships with the `standard-minifiers` package that can be
replaced with a custom one. The
[source](https://github.com/meteor/meteor/tree/devel/packages/standard-minifiers)
of the package is a good example how to build your own minification plugin.


## Caching

Since the API allows build plugins to process multiple files at once, we encourage package authors to implement at least some in-memory caching for their plugins. Using the `getSourceHash` function for linters and compilers will allow quick incremental recompilations if the file is not reprocessed even when the contents didn't change.

For the fast rebuilds between the Isobuild process runs, plugins can implement on-disk caching. If a plugin implements the `setDiskCacheDirectory` method, it will be called from time to time with a new path on disk where the plugin can write its offline cache. The folder is correctly reset when the plugin is rebuilt or cache should be invalidated for any reason (for example, picked package versions set has changed).

### Caching-Compiler

There is a core package called `caching-compiler` that implements most of the common logic of keeping both in-memory and on-disk caches. The easiest way to implement caching correctly is to subclass the `CachingCompiler` or `MultiFileCachingCompiler` class from this package in your build plugin. `CachingCompiler` is for compilers that consider each file completely independently; `MultiFileCachingCompiler` is for compilers that allow files to reference each other. To get this class in your plugin namespace, add a dependency to the plugin definition:

```javascript
Package.registerBuildPlugin({
  name: "compileGG",
  use: [ 'caching-compiler@1.0.0' ],
  sources: [ 'plugin/compile-gg.js' ]
});
```


## Accessing File System

Since the build plugins run as part of the Meteor tool, they follow the same file-system access convention - all file system paths always look like a Unix path: using forward slashes and having a root at '/', even on Windows. For example: paths `/usr/bin/program` and `/C/Program Files/Program/program.exe` are valid paths, and `C:\Program Files\Program\program.exe` is not.

So whenever you get a path in your build plugin implementation, via `getPathInPackage` or in an argument of the `setDiskCacheDirectory` method, the path will be a Unix path.

Now, on running on Windows, the usual node modules `fs` and `path` expect to get a DOS path. To assist you to write correct code, the `Plugin` symbol provides its own versions of `fs` and `path` that you can use instead (note that all methods on `fs` are fiberized and sync versions prefer using Fibers rather than freezing the whole event loop).

Also `Plugin` provides helper functions `convertToStandardPath` and `convertToOSPath` to convert to a Unix path or to the path expected by the node libraries regardless of the path origin.

Example:

```javascript
// on Windows
var fs = Plugin.fs;
var path = Plugin.path;

var filepath = path.join('/C/Program Files', 'Program/file.txt');

console.log(filepath); // prints "/C/Program Files/Program/file.txt"

fs.writeFileSync(filepath, "Hello."); // writes to C:\Program Files\Program\file.txt

console.log(Plugin.convertToOsPath(filepath)); // prints "C:\Program Files\Program\file.txt"
```