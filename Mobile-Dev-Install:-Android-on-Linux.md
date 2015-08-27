## Key steps (for Meteor 1.2)

* Install Java Development Kit (JDK)
* Install Android Studio
* Complete the Android Studio setup wizard
* Install Android SDK Platform API 22
* Set `ANDROID_HOME` and add the tools directories to your `PATH`

### Changes from previous versions

Starting with Meteor 1.2, the bundled Android tools have been removed and a system-wide install of the Android SDK is now required. This should make it easier to keep the development toolchain up to date and helps avoid some difficult to diagnose failures. The `meteor install-sdk` command no longer attempts to download and install the Android tools for you (it has been deprecated and just points you to these instructions).

## Installing the JDK

You will need a Java Development Kit (JDK) installed. See [instructions below](#jdk) if you don't have one installed already. Note that using Ubuntu Make (see below) will take care of this for you.

## Installing Android Studio

The easiest way to install the Android SDK is by installing [Android Studio](http://developer.android.com/sdk/installing/index.html?pkg=studio), which offers a setup wizard on first launch that install the SDK and any necessary SDK tools for you, and sets up a default virtual device. 

### Using Ubuntu Make

If you're running Ubuntu, the easiest way to install Android Studio is by using Ubuntu Make, a command line tool that sets up various development environments and all dependencies for you.

If you're on Ubuntu 14.04 LTS, you'll have to add the Ubuntu Make ppa first:
* `sudo add-apt-repository ppa:ubuntu-desktop/ubuntu-make`
* `sudo apt-get update`

Then, you can install Ubuntu Make itself:
* `sudo apt-get install ubuntu-make`

And finally you use Ubuntu Make to install Android Studio and all dependencies:
* `umake android`

### Completing the Android Studio setup wizard
After installing Android Studio, launch the app and go through the steps in the wizard to set up your Android development environment.

## Installing Android SDK Platform API 22

Unfortunately, the Android Studio setup wizard only downloads the most recent SDK Platform (API 23), while Cordova requires API 22. That means you'll have to install the Android SDK Platform API 22 manually:
* You can launch the SDK Manager from within Android Studio (see [here](http://developer.android.com/tools/help/sdk-manager.html)).
* There might be other downloads selected. You don't need these, so click 'Deselect All' to deselect these. Open the 'Android 5.1.1 (API 22)' folder and select 'SDK Platform'. Then click the 'Install' button to start the installation and wait for it to complete. You can quit Android Studio after this is done.

## Setting ANDROID_HOME and adding the tools directories to your PATH

* Set the `ANDROID_HOME` environment variable to the location of the Android SDK. If you've used the Android Studio setup wizard, it should be installed in `~/Android/Sdk` by default.
* Add `ANDROID_HOME/tools`, and `ANDROID_HOME/platform-tools` to your PATH.

---

## Key steps (for older versions of Meteor):

* Install the Java Development Kit (JDK)
* Install 32 bit libraries (if you're on 64 bit)
* Make sure KVM is enabled
* Install Android SDKs

<a name="jdk"></a>
## Installing the JDK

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

## Install Android SDKs

To finish the installation you must run

    meteor install-sdk android

in a terminal. It will download the remainder of the necessary files and set up the Android development environment.