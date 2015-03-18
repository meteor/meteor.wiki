Hello package author!

We are about to release the official port of Meteor to the Windows operating system. For most packages, this will be a smooth transition - JavaScript runs pretty much just as well on Windows as it does on Mac or Linux. However, if your package has binary NPM dependencies and you are using `meteor publish-for-arch` to publish builds, you will need to publish a new build for Windows.

1. Bump the version of your package. Since your existing version was published with a release that doesn't work on Windows, you will need to publish a new version. _Note: If you are doing your initial publish from a `WINDOWS-PREVIEW` release, make sure to put `versionsFrom("METEOR@x.y.z")` in your `package.js` instead of just `versionsFrom("x.y.z")`_
2. Publish the package with `meteor publish --release WINDOWS-PREVIEW@XXX`. This will not change your package dependencies - those are set by `package.js` and will not be affected by the release you use to publish.
3. Follow the directions printed in the terminal to publish your package on all 4 supported platforms, including Windows.

Encourage Windows preview users to test your package so that you know it will work when the official release comes out!

### Dealing with long path lengths

We have an internal API, `Npm.strip`, which lets you exclude paths from the resulting package bundle. Use this if you get the "Path too long" error:

```
Npm.strip({
  "uglify-js": ["test/"],
  "css-parse": ["test/"],
  "css-stringify": ["test/"],
});
```

This goes in your `package.js` file. See the example [here](https://github.com/meteor/meteor/blob/601f007922680f23d9af73966c3ad6057adaa7cd/packages/minifiers/package.js#L12).

Currently, this solution does not work with build plugins, but we're on it.