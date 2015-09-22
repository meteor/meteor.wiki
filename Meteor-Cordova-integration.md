You can build Meteor apps for iOS and Android using the Cordova integration.

## Installation

### iOS

To run your app in an iOS simulator or on your iOS device, you'll need [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).
Open Xcode and accept the license terms to finish the installation.

You can find more detailed instructions [here](https://github.com/meteor/meteor/wiki/Mobile-Development-Install:-iOS-on-Mac).

### Android

You'll need to have Android tools and a Java Development Kit installed. Please refer to the installation instructions for [Mac](https://github.com/meteor/meteor/wiki/Mobile-Development-Install:-Android-on-Mac) or [Linux](https://github.com/meteor/meteor/wiki/Mobile-Development-Install:-Android-on-Linux) for more details.

We also have pages explaining how to debug and run Meteor apps on a physical [[iOS|How-to-run-your-app-on-an-iOS-device]] or [[Android|How-to-run-your-app-on-an-Android-device]] device.

## Command Line Interface

### Adding/removing platforms

Every Meteor project targets a set of "platforms". Platforms can be added to a Meteor project with `meteor add-platform`.

* `meteor add-platform ios` adds the iOS platform to a project.
* `meteor add-platform android` adds the Android platform to a project.
* `meteor remove-platform ios android` will remove the iOS and Android platforms from a project.
* `meteor list-platforms` lists the targeted platforms of an app.

>  The [Crosswalk plugin] (https://crosswalk-project.org/documentation/cordova/cordova_4.html) offers a hugely improved web view on older Android versions. It replaces the standard Android WebView with a version based on Chromium, the open source project behind Google Chrome. You can add the plugin to your app after adding the Android platform with `meteor add crosswalk`.

### Running a Meteor mobile app

Once your app has a set of platforms, you can run your app locally, using either a simulator or a physical device.

#### Running in a simulator

* `meteor run ios` runs your Meteor app in an iOS simulator and starts the server.
* `meteor run android` runs your Meteor app in an Android simulator and starts the server.

Both commands will start the Meteor server and an emulator, and connect the emulator to the locally running server. For Android, the logs from the emulator will appear in the console where the command was executed.

> As a known issue, we do not show logging output when running on the iOS Simulator. As a workaround, you can use meteor run ios-device to open the project in Xcode and watch the console output in the debug area.

#### Running on a physical device

In order to test on a physical device, you must specify the host and port of the local server. Most likely, this will be the same as the local IP of your computer. Your device and the computer running the server should be connected to the same local network and the network configuration should allow such scenario.

* `meteor run android-device -p <local port>`runs your app on an Android device and spawns a server locally. The Android device will connect to the server at `<local IP>:<local port>`. You can use the `--mobile-server` option to specify a different server for the Android device to connect to (e.g. `meteor run android-device --mobile-server https://example.com`).
* `meteor run ios-device -p <local port>` will open the Meteor Cordova project in Xcode, allowing you to run on your iOS device from the Xcode interface. As with `meteor run android-device`, you can use the `--mobile-server` option to specify a server for the mobile client to connect to.

Your mobile device and computer must be connected to the same network for client-server communication to work.

* To test on an iOS device, you will have to [follow some steps in Xcode](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/LaunchingYourApponDevices/LaunchingYourApponDevices.html).
* To distribute an app on the iOS App Store, you will need to join the [Apple Developer Program](https://developer.apple.com/programs/).
* To test on an Android device, you may have to [enable 'developer tools'](http://developer.android.com/tools/device.html) on your phone.

### Advanced commands

`meteor run android-device --mobile-server <host>:<port>` will point mobile builds to `<host>:<port>` as a meteor server while not affecting the web-server running locally.

`meteor run` can also take a `--verbose` argument which prints the full Cordova builds logs.

### Building

`meteor build <bundle path> --server <host>:<port>` builds your app.

This will generate a directory at `<target bundle path>` which includes a server deployment tarball, and the project source for each targeted mobile platform in the `/ios/` and `/android/` directories.

The `<host>` and `<port>` should be the `<host>` and `<port>` of the target server environment.


### Testing

`meteor test-packages [--ios] [--android] [--ios-device] [--android-device]` runs Tinytests on the specified device(s).

`meteor test-packages` can also take a `--verbose` argument which prints the full Cordova builds logs.

## Adding Cordova-specific Javascript code to your application

The same way you can use `Meteor.isServer` and `Meteor.isClient` booleans to separate your client-side code and server-side code, you can use `Meteor.isCordova` constant to separate your Cordova-specific code from the rest of code shipped to browsers and mobile devices.

```js
if (Meteor.isServer) {
  console.log("Printed on the server");
}

if (Meteor.isClient) {
  console.log("Printed in browsers and mobile apps");
}

if (Meteor.isCordova) {
  console.log("Printed only in mobile cordova apps");
}
```

Any functionality which relies on a Cordova plugin should wrap code in a `Meteor.startup()` block. For example, when using the Cordova geolocation plugin:

```js
Meteor.startup(function () {
    // The correct way
    navigator.geolocation.getCurrentPosition(success));
});

// Will not work
navigator.geolocation.getCurrentPosition(success));
```

## Using Meteor packages with mobile functionality

Ideally a good Meteor package would work well on both mobile platforms and on the web. Some isomorphic packages providing functionality like geolocation and camera support are built by MDG and are available on Atmosphere and GitHub: https://github.com/meteor/mobile-packages


## Meteor packages with Cordova dependencies

A Meteor package can register a dependency on a Cordova plugin with the `Cordova.depends()` syntax. For example, a Meteor package that depends on the Cordova "camera" plugin would add the following JavaScript to its `package.js`:

```js
Cordova.depends({
    'cordova-plugin-camera': '1.2.0'
});
```

Any project that includes this package will now have the `navigator.camera` object in its global scope. Note that this will pollute the global scope, so be careful to include all the necessary plugins when developing a package.

If the desired plugin version is not published on [npm](https://www.npmjs.com/search?q=ecosystem%3Acordova) yet, you can specify a Git URL for obtaining the plugin:

```js
Cordova.depends({
    'com.phonegap.plugins.facebookconnect': 'https://github.com/Wizcorp/phonegap-facebook-plugin.git#5dbb1583168558b4447a13235283803151cb04ec'
});
```

Usually the URL looks like this: `https://github.com/Author/Repo.git#COMMIT-SHA`. Meteor uses URLs with SHAs, so it is easy to prove the repeatability of builds (SHAs always point at the same commit, tags and branches can point on multiple commits over time).

> Be sure to only use Cordova plugins after they are fully loaded. The easiest way to do this is to call them from inside `Meteor.startup()`.

In addition, packages can include a different set of files for Cordova builds and browser builds with `addFiles`:

* `api.addFiles('foo.js', 'web.cordova')`: includes `foo.js` in only Cordova builds.
* `api.addFiles('bar.js', 'web.browser')`: includes `bar.js` in only browser builds.
* `api.addFiles('baz.js', 'web')`: includes `baz.js` in all client builds.

The same syntax can be used for `api.use`, `api.imply`, and `api.export`.

## Using Cordova plugins directly in your application

You can use Cordova plugins directly in your application without wrapping the plugin into a Meteor package.
Similar to Meteor packages, you can add them to your application with `meteor add` command prepending the plugin names with the `cordova` namespace:

```sh
# Add plugin from npm
meteor add cordova:cordova-plugin-camera@1.2.0

# Add plugin from a Git URL
# (make sure you use the correct plugin ID from plugin.xml)
meteor add cordova:com.phonegap.plugins.facebookconnect@https://github.com/Wizcorp/phonegap-facebook-plugin.git#5dbb1583168558b4447a13235283803151cb04ec

# list of added plugins will also show up in meteor list
meteor list

# remove plugins
meteor remove cordova:org.apache.cordova.cam
meteor remove cordova:com.phonegap.plugins.facebookconnect
```

Note: right now we don't resolve any versions conflicts between plugins directly added to your app and plugins used by Meteor packages. One will most likely override another but in not a particularly intelligent way.

Cordova plugins will expose methods to the global scope.

## Cordova plugins configuration

Some Cordova plugins, such as the "Facebook Connect" plugin, require build-time variables such as an APP_ID or APP_NAME. To include these variables in your Cordova build, set them up in your [Mobile Configuration file](http://docs.meteor.com/#mobileconfigjs).

# Hot Code Push

By default, Meteor will push new versions of an application to connected clients. 

Every time the mobile app client notices a new version, the whole source-code of the new version is downloaded to application's internal storage. After the download is finished, the app reloads.

Later, when the app boots up, before loading the bundled application code shipped through App Store or Play Store, app tries to load from the internal storage copy. In case of files not being found on disk, the app falls-back to the code shipped with the app container.

> If you push a malformed version of your app to the clients, your clients can get stuck in a state where they cannot download a newer (fixed) version. In that case your best bet is to either push a new version through App Store or Play Store, or tell your users to clean the application data (that's where the malformed version of the app is stored).

> If you change the set of used Cordova plugins providing native functionality, there is no way to push such updates to the clients with a Hot Code Push reload. Such updates should be made to the app container and pushed through App Store or Play Store.

# Advanced Build Customization

Most of the build configuration can be done in [Mobile Configuration file](http://docs.meteor.com/#mobileconfigjs) starting from Meteor 0.9.4.

Sometimes you might need to override parts of the Cordova project that Meteor generates for you in the `project/.meteor/local/cordova-build` directory. For example, you might need to add some files to the build process in an ad-hoc way.

For these and other advanced purposes we have created a special top-level folder called `cordova-build-override`. The whole file tree of this directory will be `cp -R` (copied overwriting existing files) to the Cordova project right before the build and compilation step.

For example: if you want to have a customized `config.xml`, you can put it in `project/cordova-build-override/config.xml`.

# Known Issues

* All the assets in `/public` folder will be shipped to the client mobile app on every update of your code. And, in addition to that, a change of an asset is not noticed. The asset will be pushed with the next source code change.

* Don't run your iOS apps from `/tmp` folder! The `Ld` linker will fail, there is nothing we can do about it. It happens because linker gets confused by symlinks in `/private/tmp`.

* 9-patch launch screen images don't quite work for Android. This is a limitation of Cordova that has not been worked around yet.

Please report any additional issues on GitHub.