### Changes from previous versions

Starting with Meteor 1.2, the bundled Android tools have been removed and a system-wide install of the Android SDK is now required. This should make it easier to keep the development toolchain up to date and helps avoid some difficult to diagnose failures. The `meteor install-sdk` command no longer attempts to download and install the Android tools for you (it has been deprecated and just points you to these instructions).

### Android Studio

The easiest way to get a working Android development environment is by installing [Android Studio](http://developer.android.com/sdk/index.html), which offers a setup wizard on first launch that installs the Android SDK Tools for you, and sets up a default virtual device (see [below for more detailed instructions](#installing-android-studio-and-completing-the-setup-wizard)). 

There is no need to use Android Studio if you prefer a stand-alone install however. Just make sure you install the most recent versions of the Android SDK Tools, SDK Platform API 22, and set up a virtual device.

## Key steps

* [Install Java Development Kit (JDK)](#jdk)
* [Install Android Studio and complete the setup wizard](#installing-android-studio-and-completing-the-setup-wizard)
* [Install Android SDK Platform API 22](#android-sdk-platform)
* [Optionally: Set `ANDROID_HOME` and add the tools directories to your `PATH`](#set-env)

<a name="jdk"></a>
## Installing the JDK

1. Open the [Oracle Java website](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and select the Java Platform (JDK)

  <img alt="Select JDK" src="images/screenflows/mac-install-jdk/1-pick-jdk.png" height=377 />

2. Check the box to accept the license agreement, and select the Mac OS X disk image file (`jdk-8u**-macosx-x64.dmg`)

  <img alt="Download JDK" src="images/screenflows/mac-install-jdk/2-download-jdk.png" height=377 />

3. Open the downloaded disk image.

  <img alt="Open disk image" src="images/screenflows/mac-install-jdk/3-open-dmg.png" height=364 />

4. Launch the Java package installer.

  <img alt="Launch installer" src="images/screenflows/mac-install-jdk/4-open-pkg.png" height=379 />

5. Click "Continue" then "Install".

  <img alt="Click Continue" src="images/screenflows/mac-install-jdk/5-continue.png" height=414 />


  <img alt="Click Install" src="images/screenflows/mac-install-jdk/6-install.png" height=414 />

6. Type your password and press enter.

  <img alt="Enter your password" src="images/screenflows/mac-install-jdk/7-password.png" height=347 />

7. Finish the installation by clicking Close.

  <img alt="Enter your password" src="images/screenflows/mac-install-jdk/8-close.png" height=414 />

## Installing Android Studio and completing the setup wizard

1. Open the [Android Studio website](http://developer.android.com/sdk/index.html), and click on the 'Download Android Studio for Mac' button.

2. Read and accept the license agreement, and click on another 'Download Android Studio for Mac' button.

3. Open the downloaded disk image and move Android Studio to Applications.

  <img alt="Install Android Studio" src="images/screenflows/mac-install-android-studio/android-studio-install.png" height=500 />

4. Launch the Android Studio app. Select a standard installation and wait while the setup wizard downloads and installs the components that are needed for a working Android development environment.

<a name="android-sdk-platform"></a>
## Installing Android SDK Platform API 22

Unfortunately, the Android Studio setup wizard only downloads the most recent SDK Platform (API 23), while Cordova requires API 22. That means you'll have to install the Android SDK Platform API 22 manually.

5. Click on 'Configure'.

  <img alt="Configure" src="images/screenflows/mac-install-android-studio/android-studio-configure.png" height=500 />

6. And then on 'SDK Manager'.

  <img alt="Launch SDK Manager" src="images/screenflows/mac-install-android-studio/android-studio-launch-sdk-manager.png" height=500 />

7. The Android SDK Manager launches. There might be other downloads selected. You don't need these, so click 'Deselect All'. Open the 'Android 5.1.1 (API 22)' folder and select 'SDK Platform'. Then click the 'Install' button.

  <img alt="SDK Platform select" src="images/screenflows/mac-install-android-studio/android-sdk-platform-22-select.png" height=500 />

8. You'll have to read and accept the license agreement before you can start the installation. Then wait for it to complete. You can quit Android Studio after this is done.

  <img alt="SDK Platform accept license" src="images/screenflows/mac-install-android-studio/android-sdk-platform-22--accept-license.png" height=500 />

<a name="set-env"></a>
## Optionally: Setting ANDROID_HOME and adding the tools directories to your PATH

Cordova will detect the Android SDK installed in various standard locations automatically, including the default directory Android Studio uses. So this step is not strictly required, although it is recommended if you plan on running the Android tools yourself from the command line.

* Set the `ANDROID_HOME` environment variable to the location of the Android SDK. If you've used the Android Studio setup wizard, it should be installed in `~/Library/Android/sdk` by default.
* Add `$ANDROID_HOME/tools`, and `$ANDROID_HOME/platform-tools` to your PATH.