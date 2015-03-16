## Key steps:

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
