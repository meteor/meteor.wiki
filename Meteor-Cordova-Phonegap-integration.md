You can now build Meteor apps for iOS and Android!

## Installation

### iOS

To run your app in an iOS simulator or on your iOS device, you'll need [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).
Open Xcode and accept the license terms to finish the installation.

### Android

No special installation of Android Development Kit necessary. The first time a build for Android occurs, Meteor will download and install the necessary toolchain in a bundle (around 300MB-350MB depending on your host platform).

You also need to have a Java Development Kit installed, if you don't you will be prompted to install one.

If you are on a 64-bit version of a Linux distribution, you might need to install extra 32-bit libs. For Ubuntu 14.04 it would be:

```
sudo apt-get install lib32z1 lib32stdc++6
```

If you already have the Android Development Kit installed on your system and you don't want Meteor to install another one, be sure to set the `USE_GLOBAL_ADK` environment variable with every command. Example:

    env USE_GLOBAL_ADK=t meteor run android    # will run android and adb from global PATH

We have pages explaining how to debug and run Meteor apps on a physical [[iOS|How-to-run-your-app-on-an-iOS-device]] or [[Android|How-to-run-your-app-on-an-Android-device]] device.

## Command Line Interface

### Adding/removing platforms

Every Meteor project targets a set of "platforms". Platforms can be added to a Meteor project with `meteor add-platform`.

* `meteor add-platform ios` adds the iOS platform to a project.
* `meteor add-platform android` adds the Android platform to a project.
* `meteor remove-platform ios android` will remove the iOS and Android platforms from a project.
* `meteor list-platforms` lists the targeted platforms of an app.

### Running a Meteor mobile app

Once your app has a set of platforms, you can run your app locally, using either a simulator or a physical device.

#### Running in a simulator

* `meteor run ios` runs your Meteor app in an iOS simulator and starts the server.
* `meteor run android` runs your Meteor app in an Android simulator and starts the server.

Both commands will start the Meteor server and an emulator, and connect the emulator to the locally running server. The logs from the emulator will appear in the console where the command was executed.

> When running on iOS, a black screen may initially appear upon starting the simulator. If this happens, restart the app by pressing the "home" button at the bottom of the simulator and then clicking on your app. This only happens in the simulator, not on a real device.

#### Running on a physical device

In order to test on a physical device, you must specify the host and port of the local server. Most likely, this will be the same as the local IP of your computer. Your device and the computer running the server should be connected to the same local network and the network configuration should allow such scenario.

* `meteor run android-device -p <local port>`runs your app on an Android device and spawns a server locally. The Android device will connect to the server at `<local IP>:<local port>`. You can use the `--mobile-server` option to specify a different server for the Android device to connect to (e.g. `meteor run android-device --mobile-server https://example.com`).
* `meteor run ios-device -p <local port>` will open the Meteor Cordova/Phonegap project in Xcode, allowing you to run on your iOS device from the Xcode interface. As with `meteor run android-device`, you can use the `--mobile-server` option to specify a server for the mobile client to connect to.

Your mobile device and computer must be connected to the same network for client-server communication to work.

* To test on an iOS device or distribute on the iOS store, you will need an [Apple iOS Developer Account](https://developer.apple.com/programs/ios/). 
* To test on an iOS device, you will also have to [provision your device through Xcode](https://developer.apple.com/library/mac/recipes/xcode_help-devices_organizer/articles/provision_device_for_development-generic.html#//apple_ref/doc/uid/TP40010392-CH1-SW1).
* To test on an Android device, you may have to [enable 'developer tools'](http://developer.android.com/tools/device.html) on your phone.

### Advanced commands

`meteor run android-device --mobile-server <host>:<port>` will point mobile builds to `<host>:<port>` as a meteor server while not affecting the web-server running locally.

`meteor run` can also take a `--verbose` argument which prints the full Cordova/Phonegap builds logs.

### Building

`meteor build <bundle path> --server <host>:<port>` builds your app.

This will generate a directory at `<target bundle path>` which includes a server deployment tarball, and the project source for each targeted mobile platform in the `/ios/` and `/android/` directories.

The `<host>` and `<port>` should be the `<host>` and `<port>` of the target server environment.


### Testing

`meteor test-packages [--ios] [--android] [--ios-device] [--android-device]` runs Tinytests on the specified device(s).

`meteor test-packages` can also take a `--verbose` argument which prints the full Cordova/Phonegap builds logs.

### Configuring Android Virtual Devices

Meteor tries to set up a virtual device for you, but it's possible that it will be incorrect or misconfigured for your machine. You can open the Android configuration tool from Meteor's environment by calling the following command:

    meteor configure-android

> In particular, you may want to use this to install a faster emulator on Intel-based machines by adding an Intel device image and installing the Intel HAX accelerator.

## Adding Cordova/Phonegap-specific Javascript code to your application

The same way you can use `Meteor.isServer` and `Meteor.isClient` booleans to separate your client-side code and server-side code, you can use `Meteor.isCordova` constant to separate your Cordova/Phonegap-specific code from the rest of code shipped to browsers and mobile devices.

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

Any functionality which relies on a Cordova/Phonegap plugin should wrap code in a `Meteor.startup()` block. For example, when using the Cordova/Phonegap geolocation plugin:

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


## Meteor packages with Cordova/Phonegap dependencies

A Meteor package can register a dependency on a Cordova/Phonegap plugin with the `Cordova.depends()` syntax. For example, a Meteor package that depends on the Cordova/Phonegap "camera" plugin would add the following JavaScript to its `package.js`:

```js
Cordova.depends({
    'org.apache.cordova.camera': '0.3.1'
});
```

Any project that includes this package will now have the `navigator.camera` object in its global scope. Note that this will pollute the global scope, so be careful to include all the necessary plugins when developing a package.

If the desired plugin version is not published on the [Cordova/Phonegap Registry](http://plugins.cordova.io/) yet, you can specify the GitHub tarball url for obtaining the plugin:

```js
Cordova.depends({
    'com.phonegap.plugins.facebookconnect': 'https://github.com/Wizcorp/phonegap-facebook-plugin/tarball/0e61babb65bc1716b957b6294c7fdef3ce6ace79'
});
```

Usually the url looks like this: `https://github.com/Author/Repo/tarball/COMMIT-SHA`. Meteor uses tarball urls with shas, so it is easy to prove the repeatability of builds (shas always point at the same commit, tags and branches can point on multiple commits over time).

> Be sure to only use Cordova/Phonegap plugins after they are fully loaded. The easiest way to do this is to call them from inside `Meteor.startup()`.

In addition, packages can include a different set of files for Cordova/Phonegap builds and browser builds with `addFiles`:

* `api.addFiles('foo.js', 'web.cordova')`: includes `foo.js` in only Cordova/Phonegap builds.
* `api.addFiles('bar.js', 'web.browser')`: includes `bar.js` in only browser builds.
* `api.addFiles('baz.js', 'web')`: includes `baz.js` in all client builds.

The same syntax can be used for `api.use`, `api.imply`, and `api.export`.

## Using Cordova plugins directly in your application

You can use Cordova plugins directly in your application without wrapping the plugin into a Meteor package.
Similar to Meteor packages, you can add them to your application with `meteor add` command prepending the plugin names with the `cordova` namespace:

```sh
# Add plugin from plugin registry (https://plugins.cordova.io/)
meteor add cordova:org.apache.cordova.camera@0.3.1

# Add plugin from a tarball url
# (make sure you use the correct plugin id from plugin.xml)
meteor add cordova:com.phonegap.plugins.facebookconnect@https://github.com/Wizcorp/phonegap-facebook-plugin/tarball/0e61babb65bc1716b957b6294c7fdef3ce6ace79

# list of added plugins will also show up in meteor list
meteor list

# remove plugins
meteor remove cordova:org.apache.cordova.cam
meteor remove cordova:com.phonegap.plugins.facebookconnect
```

Note: right now we don't resolve any versions conflicts between plugins directly added to your app and plugins used by Meteor packages. One will most likely override another but in not a particularly intelligent way.

Cordova plugins will expose methods to the global scope.

## Cordova plugins configuration

Some Cordova/Phonegap plugins, such as the "Facebook Connect" plugin, require build-time variables such as an APP_ID or APP_NAME. To include these variables in your Cordova/Phonegap build, set them up in your [Mobile Configuration file](http://docs.meteor.com/#mobileconfigjs).

# Hot Code Push

By default, Meteor will push new versions of an application to connected clients. 

Every time the mobile app client notices a new version, the whole source-code of the new version is downloaded to application's internal storage. After the download is finished, the app reloads.

Later, when the app boots up, before loading the bundled application code shipped through App Store or Play Store, app tries to load from the internal storage copy. In case of files not being found on disk, the app falls-back to the code shipped with the app container.

> If you push a malformed version of your app to the clients, your clients can get stuck in a state where they cannot download a newer (fixed) version. In that case your best bet is to either push a new version through App Store or Play Store, or tell your users to clean the application data (that's where the malformed version of the app is stored).

> If you change the set of used Cordova/Phonegap plugins providing native functionality, there is no way to push such updates to the clients with a Hot Code Push reload. Such updates should be made to the app container and pushed through App Store or Play Store.

# Advanced Build Customization

Most of the build configuration can be done in [Mobile Configuration file](http://docs.meteor.com/#mobileconfigjs) starting from Meteor 0.9.4.

Sometimes you might need to override parts of the Cordova project that Meteor generates for you in the `project/.meteor/local/cordova-build` directory. For example, you might need to:

* Include [CrossWalk](https://crosswalk-project.org/) sources that replace the default `CordovaLib` folder
* Add some files to the build process in an ad-hoc way

For these and other advanced purposes we have created a special top-level folder called `cordova-build-override`. The whole file tree of this directory will be `cp -R` (copied overwriting existing files) to the Cordova/Phonegap project right before the build and compilation step.

For example: if you want to have a customized `config.xml`, you can put it in `project/cordova-build-override/config.xml`.

# Known Issues

* All the assets in `/public` folder will be shipped to the client mobile app on every update of your code. And, in addition to that, a change of an asset is not noticed. The asset will be pushed with the next source code change.

* Don't run your iOS apps from `/tmp` folder! The `Ld` linker will fail, there is nothing we can do about it. It happens because linker gets confused by symlinks in `/private/tmp`.

* 9-patch launch screen images don't quite work for Android. This is a limitation of Cordova/Phonegap that has not been worked around yet.

Please report any additional issues on GitHub.