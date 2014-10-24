## Key steps:

* Install Java Development Kit (JDK)
* Install HAXM (emulator acceleration)
* Install Android SDKs


<a name="jdk"></a>
## Installing the JDK

1. Open the [Oracle Java website](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and select the Java Platform (JDK)

  <img alt="Select JDK" src="images/screenflows/mac-install-jdk/1-pick-jdk.png" height=377 />

2. Agree to the license terms and select the Mac OS X image file (`jdk-8u25-macos-x64.dmg`)

  <img alt="Download JDK" src="images/screenflows/mac-install-jdk/2-download-jdk.png" height=377 />

3. Open the downloaded disk image.

  <img alt="Open disk image" src="images/screenflows/mac-install-jdk/3-open-dmg.png" height=364 />

4. Launch the Java package installer.

  <img alt="Launch installer" src="images/screenflows/mac-install-jdk/4-open-pkg.png" height=379 />

5. Click "Continue" then "Install".

  <img alt="Click Continue" src="images/screenflows/mac-install-jdk/5-continue.png" height=414 />
  <!-- separator here to ensure image heights are correct on pageload -->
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
  <!-- separator here to ensure image heights are correct on pageload -->
  <img alt="Click through" src="images/screenflows/mac-install-haxm/3-clickthrough.png" height=368 />

We recommend choosing at least 1024MB here.

  <img alt="Click through" src="images/screenflows/mac-install-haxm/4-clickthrough.png" height=389 />
  <!-- separator here to ensure image heights are correct on pageload -->
  <img alt="Click through" src="images/screenflows/mac-install-haxm/5-clickthrough.png" height=389 />
  <!-- separator here to ensure image heights are correct on pageload -->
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
