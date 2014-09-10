# Installation

## iOS

To run your app in an iOS simulator or on your iOS device, you'll need [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12)
Open Xcode to finish accept license terms and finish the installation.

## Android

No special installation necessary. The first time a build for Android occurs, Meteor will download and install the necessary toolchain in a bundle (around 300Mb-350Mb depending on your host platform). You need to have a Java Runtime Environment installed, if you don't you will be prompted to install one.

If you already have the Android Development Kit installed on your system and you don't want Meteor to install another one, be sure to set the `USE_GLOBAL_ADK` environment variable with every command. Example:

    env USE_GLOBAL_ADK=t meteor run android    # will run android and adb from global PATH

See Device Setup for information on how to debug and run Meteor apps on a physical iOS or Android device.

# Command Line Interface

## Adding/removing platforms

Every Meteor project targets a set of "platforms". Platforms can be added to a Meteor project with `meteor add-platform`.

* `meteor add-platform ios` adds the iOS platform to a project.
* `meteor add-platform android` adds the Android platform to a project.
* `meteor remove-platform ios android` will remove the iOS and Android platforms from a project.
* `meteor list-platforms` lists the targeted platforms of an app.

## Running a Meteor mobile app

Once your app has a set of platforms, you can run your app locally, using either a simulator or a physical device.

### Running in a simulator

* `meteor run ios` runs your Meteor app in an iOS simulator and starts the server.
* `meteor run android` runs your Meteor app in an Android simulator and starts the server.

Both commands will start the Meteor server and an emulator, and connect the emulator to the locally running server. The logs from the emulator will appear in the console where the command was executed.

> When running on iOS, a black screen may initially appear upon starting the simulator. If this happens, restart the app by pressing the "home" button at the bottom of the simulator and then clicking on your app. This only happens in the simulator, not on a real device.

### Running on a physical device

In order to test on a physical device, you must specify the host and port of the local server. Most likely, this will be the same as the local IP of your computer. Your device and the computer running the server should be connected to the same local network and the network configuration should allow such scenario.

* `meteor run android-device -p <local IP>:<local port>`runs your app on an Android device and spawns a server locally. The Android device will connect to the server at <local IP>. 
* `meteor run ios-device -p <local IP>:<local port>` will open the Meteor Cordova project in Xcode, allowing you to run on your iOS device from the Xcode interface. 

Your mobile device and computer must be connected to the same network for client-server communication to work.

## Advanced commands

`meteor run` can optionally take a `--no-server` option which runs the app on the listed platforms but does not spawn a local server.

For example, `meteor run ios android-device --production --no-server` will spawn a production version of your app on the ios emulator and a USB-connected Android device, and will not start a local server. 

`meteor run` can also take a `--settings` argument, see the settings section for details.

`meteor run` can also take a `--verbose` argument which prints the full Cordova builds logs.

## Building

`meteor build <bundle path> -p <host>:<port>` builds your app.

This will generate a directory at <target bundle path> which includes a server deployment tarball, and the project source for each targeted mobile platform in the `/ios/` and `/android/` directories.

The <host> and <port> should be the <host> and <port> of the target server environment.

`meteor build` can also take a `--settings` argument, see settings section for details.

## Testing

`meteor test-packages [--ios] [--android] [--ios-device] [--android-device]` runs Tinytests on the specified device(s).

`meteor test-packages` can also take a `--verbose` argument which prints the full Cordova builds logs.

## Configuring Android Virtual Devices

Meteor tries to set up a virtual device for you, but it's possible that it will be incorrect or misconfigured for your machine. You can open the Android configuration tool from Meteor's environment by calling the following command:

    meteor configure-android

> In particular, you may want to use this to install a faster emulator on Intel-based machines by adding an Intel device image and installing the Intel HAX accelerator.

# Settings

Some Cordova plugins, such as the "Facebook Connect" plugin, require build-time variables such as an APP_ID or APP_NAME. To include these variables in your Cordova build, pass `--settings [settings-path]` to `run` and `build`.

The `settings.json` file should have the following format, where the `cordova` object contains a mapping from plugin name to variables:

```js
{
    cordova: {
        "com.phonegap.plugins.facebookconnect": {
           "APP_ID": "123",
           "APP_NAME": "Foo"
        }
    },
    ...
}
```

# Adding Cordova-specific Javascript code to your application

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

# Meteor packages with Cordova dependencies

A Meteor package can register a dependency on a Cordova plugin with the `Cordova.depends()` syntax. For example, a Meteor package that depends on the Cordova "camera" plugin would add the following JavaScript to its `package.js`:

```js
Cordova.depends({
    'org.apache.cordova.camera': '0.3.1'
});
```

Any project that includes this package will now have the `navigator.camera` object in its global scope. Note that this will pollute the global scope, so be careful to include all the necessary plugins when developing a package.

If the desired plugin version is not published on Cordova Registry yet, you can specify the tarball url for obtaining the plugin:

```js
Cordova.depends({
    'com.phonegap.plugins.facebookconnect': 'https://github.com/Wizcorp/phonegap-facebook-plugin/tarball/0e61babb65bc1716b957b6294c7fdef3ce6ace79'
});
```

> Be sure to only use Cordova plugins after they are fully loaded. The easiest way to do this is to call them from inside `Meteor.startup()`.

In addition, packages can include a different set of files for Cordova builds and browser builds with `addFiles`:

* `api.addFiles('foo.js', 'client.cordova')`: includes `foo.js` in only Cordova builds.
* `api.addFiles('bar.js', 'client.browser')`: includes `bar.js` in only browser builds.
* `api.addFiles('baz.js', 'client')`: includes `baz.js` in all client builds.

The same syntax can be used for `api.use`, `api.imply`, and `api.export`.