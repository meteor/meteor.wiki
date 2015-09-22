### Changes from previous versions

Starting with Meteor 1.2, the bundled Android tools have been removed and a system-wide install of the Android SDK is now required. This should make it easier to keep the development toolchain up to date and helps avoid some difficult to diagnose failures. The `meteor install-sdk` command no longer attempts to download and install the Android tools for you (it has been deprecated and just points you to these instructions).

### Android Studio

The easiest way to get a working Android development environment is by installing [Android Studio](http://developer.android.com/sdk/index.html), which offers a setup wizard on first launch that installs the Android SDK Tools for you, and sets up a default virtual device (see [below for more detailed instructions](#installing-android-studio-and-completing-the-setup-wizard)).

There is no need to use Android Studio if you prefer a stand-alone install however. Just make sure you install the most recent versions of the Android SDK Tools, SDK Platform API 22, and set up a virtual device.

## Key steps

* Install Java Development Kit (JDK)
* Install Android Studio

> If you're running Ubuntu, the easiest way to install both a Java Development Kit and Android Studio is by using [Ubuntu Make](#using-ubuntu-make), a command line tool that sets up various development environments and all dependencies for you.
> For other distributions, you'll have to [install the JDK and Android Studio manually](#manual-installation).

* [Complete the Android Studio setup wizard](#completing-the-android-studio-setup-wizard)
* [Install Android SDK Platform API 22](#installing-android-sdk-platform-api-22)
* [Set `ANDROID_HOME` and add the tools directories to your `PATH`](#setting-android_home-and-adding-the-tools-directories-to-your-path)

## Using Ubuntu Make

If you're running Ubuntu, the easiest way to install both a Java Development Kit and Android Studio is by using Ubuntu Make, a command line tool that sets up various development environments and all dependencies for you.

If you're on Ubuntu 14.04 LTS, you'll have to add the Ubuntu Make ppa first:
* `sudo add-apt-repository ppa:ubuntu-desktop/ubuntu-make`
* `sudo apt-get update`

Then, you can install Ubuntu Make itself:
* `sudo apt-get install ubuntu-make`

And finally you use Ubuntu Make to install Android Studio and all dependencies:
* `umake android`



## Completing the Android Studio setup wizard

After installing Android Studio, launch the app. Select a standard installation and wait while the setup wizard downloads and installs the components that are needed for a working Android development environment.

## Installing Android SDK Platform API 22

Unfortunately, the Android Studio setup wizard only downloads the most recent SDK Platform (API 23), while Cordova requires API 22. That means you'll have to install the Android SDK Platform API 22 manually.

1. Click on 'Configure'.

  <img alt="Configure" src="images/screenflows/mac-install-android-studio/android-studio-configure.png" height=500 />

2. And then on 'SDK Manager'.

  <img alt="Launch SDK Manager" src="images/screenflows/mac-install-android-studio/android-studio-launch-sdk-manager.png" height=500 />

3. The Android SDK Manager launches. There might be other downloads selected. You don't need these, so click 'Deselect All'. Open the 'Android 5.1.1 (API 22)' folder and select 'SDK Platform'. Then click the 'Install' button.

  <img alt="SDK Platform select" src="images/screenflows/mac-install-android-studio/android-sdk-platform-22-select.png" height=500 />

4. You'll have to read and accept the license agreement before you can start the installation. Then wait for it to complete. You can quit Android Studio after this is done.

  <img alt="SDK Platform accept license" src="images/screenflows/mac-install-android-studio/android-sdk-platform-22--accept-license.png" height=500 />

## Setting ANDROID_HOME and adding the tools directories to your PATH

* Set the `ANDROID_HOME` environment variable to the location of the Android SDK. If you've used the Android Studio setup wizard, it should be installed in `~/Android/Sdk` by default.
* Add `ANDROID_HOME/tools`, and `ANDROID_HOME/platform-tools` to your PATH.

---

## Manual installation

### Installing the JDK

#### On Debian/Ubuntu:

```sudo apt-get update; sudo apt-get install --yes openjdk-7-jdk```

#### On RedHat/CentOS

```sudo yum install -y java-1.7.0-openjdk-devel```

#### Other distributions

See your Linux distribution's documentation for how to install a JDK, or visit [Oracle's Java download page](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

<a name="libs32"></a>
## 32 bit libraries

If you're running on a 64 bit machine, the Android SDK & emulator also needs some 32 bit libraries:

#### On Debian/Ubuntu:
```sudo apt-get update; sudo apt-get install --yes lib32z1 lib32stdc++6```

#### On RedHat/CentOS
```sudo yum install -y glibc.i686 zlib.i686 libstdc++.i686 ncurses-libs.i686```

<a name="haxm"></a>
## Installing Android emulator acceleration (KVM)

KVM is the name of the software used on Linux to accelerate the Android emulator.

`/dev/kvm` should exist if KVM is enabled.

KVM is a kernel module and on most modern Linuxes, if your hardware supports it, it will be enabled automatically.

To check if your CPU supports the required virtualization extensions, see if this prints a number other than 0:

```egrep -c '(vmx|svm)' /proc/cpuinfo```

You should also check that "VT-X" or "Virtualization" is enabled in your BIOS settings.

Note that KVM will not be enabled if you're running under virtualization (e.g. on EC2, on in VMWare/VirtualBox/Xen).

### Install Android Studio

Follow the instructions [here](http://developer.android.com/sdk/installing/index.html).