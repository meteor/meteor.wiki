## Key steps:

* Install Java Development Kit (JDK)
* Install HAXM
* Run `meteor install-sdk android`


<a name="jdk"></a>
## Installing the JDK

1. Open the [Oracle Java website](http://www.oracle.com/technetwork/java/javase/downloads/index.html), and select 

  ![Select JDK](images/screenflows/mac-install-jdk/1-pick-jdk.png)

2. Agree to the license terms and select the Mac OS X image file (.dmg)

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
## Installing HAXM

Download the [Intel HAXM installation package](https://android-bundle.s3.amazonaws.com/haxm/IntelHAXM_1.0.8.mpkg) and install it.


## Run `meteor install-sdk android`

To finish the installation you must run

    meteor install-sdk android

in a terminal. It will download the remainder of the necessary files and set up the Android development environment.

![Run meteor install-sdk android](images/screenflows/mac-terminal-run-install-sdk-android.png)
