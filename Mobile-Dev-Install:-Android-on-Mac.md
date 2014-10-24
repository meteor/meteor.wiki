## Key steps:

* Install Java Development Kit (JDK)
* Install HAXM (emulator acceleration)
* Install Android SDKs


<a name="jdk"></a>
## Installing the JDK

1. Open the [Oracle Java website](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and select the Java Platform (JDK)

  <img src="images/screenflows/mac-install-jdk/1-pick-jdk.png" height=500 alt="Select JDK" />

2. Agree to the license terms and select the Mac OS X image file (`jdk-8u25-macos-x64.dmg`)

  ![Download JDK](images/screenflows/mac-install-jdk/2-download-jdk.png)

3. Open the downloaded disk image.

  ![Open disk image](images/screenflows/mac-install-jdk/3-open-dmg.png)

4. Launch the Java package installer.

  ![Launch installer](images/screenflows/mac-install-jdk/4-open-pkg.png)

5. Click "Continue" then "Install".

  ![Click Continue](images/screenflows/mac-install-jdk/5-continue.png)
  ![Click Install](images/screenflows/mac-install-jdk/6-install.png)

6. Type your password and press enter.

  ![Enter your password](images/screenflows/mac-install-jdk/7-password.png)

7. Finish the installation by clicking Close.

  ![Enter your password](images/screenflows/mac-install-jdk/8-close.png)



<a name="haxm"></a>
## Installing HAXM (emulator acceleration)

1. [Click here](https://android-bundle.s3.amazonaws.com/haxm/IntelHAXM_1.0.8.mpkg) to download the Intel HAXM installation package.

2. Open the downloaded package.

  ![Open the package](images/screenflows/mac-install-haxm/1-open-pkg.png)

3. Click through the installation flow.  When prompted for a memory size, we recommend at least 1024MB.

  ![Click through](images/screenflows/mac-install-haxm/2-clickthrough.png)
  ![Click through](images/screenflows/mac-install-haxm/3-clickthrough.png)

We recommend choosing at least 1024MB here.

  ![Click through](images/screenflows/mac-install-haxm/4-clickthrough.png)
  ![Click through](images/screenflows/mac-install-haxm/5-clickthrough.png)
  ![Click through](images/screenflows/mac-install-haxm/6-clickthrough.png)

4. Type your password and press enter.

  ![Enter your password](images/screenflows/mac-install-haxm/7-password.png)


5. Press OK to allow MacOS to load the HAXM kernel module

  ![Allow Kernel Extension](images/screenflows/mac-install-haxm/8-ok-kernel.png)

6. All done. Click Close to finish the installation.

  ![Click close](images/screenflows/mac-install-haxm/9-close.png)



## Install Android SDKs

To finish the installation you must run

    meteor install-sdk android

in a terminal. It will download the remainder of the necessary files and set up the Android development environment.

![Run meteor install-sdk android](images/screenflows/mac-terminal-run-install-sdk-android.png)
