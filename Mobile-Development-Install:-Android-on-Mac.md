## Key steps (for Meteor 1.2)

* Install Java Development Kit (JDK)
* Install Android Studio and complete the setup wizard
* Install Android SDK Platform API 22
* Optionally: Set `ANDROID_HOME` and add the tools directories to your `PATH`

### Changes from previous versions

Starting with Meteor 1.2, the bundled Android tools have been removed and a system-wide install of the Android SDK is now required. This should make it easier to keep the development toolchain up to date and helps avoid some difficult to diagnose failures. The `meteor install-sdk` command no longer attempts to download and install the Android tools for you (it has been deprecated and just points you to these instructions).

## Installing the JDK

You will need a Java Development Kit (JDK) installed. See [instructions below](#jdk) if you don't have one installed already.

## Installing Android Studio and completing the setup wizard

The easiest way to install the Android SDK is by installing [Android Studio](http://developer.android.com/sdk/installing/index.html?pkg=studio), which offers a setup wizard on first launch that install the SDK and any necessary SDK tools for you, and sets up a default virtual device (it also installs HAXM emulator acceleration). After downloading Android Studio, launch the app and go through the steps in the wizard to set up your Android development environment.

## Installing Android SDK Platform API 22

Unfortunately, the Android Studio setup wizard only downloads the most recent SDK Platform (API 23), while Cordova requires API 22. That means you'll have to install the Android SDK Platform API 22 manually:
* You can launch the SDK Manager from within Android Studio (see [here](http://developer.android.com/tools/help/sdk-manager.html)).
* There might be other downloads selected. You don't need these, so click 'Deselect All' to deselect these. Open the 'Android 5.1.1 (API 22)' folder and select 'SDK Platform'. Then click the 'Install' button to start the installation and wait for it to complete. You can quit Android Studio after this is done.

## Optionally: Setting ANDROID_HOME and adding the tools directories to your PATH

Cordova will detect the Android SDK installed in various standard locations automatically, including the default directory Android Studio uses. So this step is not strictly required, although it is recommended if you plan on running the Android tools yourself from the command line.

* Set the `ANDROID_HOME` environment variable to the location of the Android SDK. If you've used the Android Studio setup wizard, it should be installed in `~/Library/Android/sdk` by default.
* Add `ANDROID_HOME/tools`, and `ANDROID_HOME/platform-tools` to your PATH.