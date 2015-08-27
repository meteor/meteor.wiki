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

---

## Key steps (for older versions of Meteor):

* Install Java Development Kit (JDK)
* Install HAXM (emulator acceleration)
* Install Android SDKs


<a name="jdk"></a>
## Installing the JDK

1. Open the [Oracle Java website](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and select the Java Platform (JDK)

  <img alt="Select JDK" src="images/screenflows/mac-install-jdk/1-pick-jdk.png" height=377 />

2. Agree to the license terms and select the Mac OS X image file (`jdk-8u45-macosx-x64.dmg`)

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



<a name="haxm"></a>
## Installing HAXM (emulator acceleration)

1. [Click here](https://android-bundle.s3.amazonaws.com/haxm/IntelHAXM_1.0.8.mpkg) to download the Intel HAXM installation package.

2. Open the downloaded package.

  <img alt="Open the package" src="images/screenflows/mac-install-haxm/1-open-pkg.png" height=349 />

3. Click through the installation flow.  When prompted for a memory size, we recommend at least 1024MB.

  <img alt="Click through" src="images/screenflows/mac-install-haxm/2-clickthrough.png" height=414 />


  <img alt="Click through" src="images/screenflows/mac-install-haxm/3-clickthrough.png" height=368 />

We recommend choosing at least 1024MB here.

  <img alt="Click through" src="images/screenflows/mac-install-haxm/4-clickthrough.png" height=389 />


  <img alt="Click through" src="images/screenflows/mac-install-haxm/5-clickthrough.png" height=389 />


  <img alt="Click through" src="images/screenflows/mac-install-haxm/6-clickthrough.png" height=389 />

4. Type your password and press enter.

  <img alt="Enter your password" src="images/screenflows/mac-install-haxm/7-password.png" height=347 />


5. Press OK to allow MacOS to load the HAXM kernel module

  <img alt="Allow Kernel Extension" src="images/screenflows/mac-install-haxm/8-ok-kernel.png" height=334 />

6. All done. Click Close to finish the installation.

  <img alt="Click close" src="images/screenflows/mac-install-haxm/9-close.png" height=360 />



## Install Android SDKs

To finish the installation you must run

    meteor install-sdk android

in a terminal. It will download the remainder of the necessary files and set up the Android development environment.

<img alt="Run meteor install-sdk android" src="images/screenflows/mac-terminal-run-install-sdk-android.png" height=407 />