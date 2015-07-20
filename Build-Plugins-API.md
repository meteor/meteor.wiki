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
    ...
  });
}
```

Each file in the list is an object that has all the methods provided by all
build plugins, described above.


## Compilers
XXX
## Minifiers
XXX