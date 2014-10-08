## Key steps:

* Install JDK
* Make sure KVM is enabled


<a name="jdk"></a>
## Installing the JDK

### On Debian/Ubuntu:

```
sudo apt-get install --yes openjdk-7-jdk
```

If you're on a 64 bit machine, the emulator also needs some 32 bit libraries:
```
sudo apt-get install --yes lib32z1 lib32stdc++6
```


### On RedHat/CentOS

```sudo yum install -y java-1.7.0-openjdk-devel```

If you're on a 64 bit machine, the emulator also needs some 32 bit libraries:
```
sudo yum install -y glibc.i686 zlib.i686 libstdc++.i686 ncurses-libs.i686
```

<a name="haxm"></a>
## Installing KVM

`/dev/kvm` should exist if KVM is enabled.

KVM is a kernel module and on most modern Linuxes, if your hardware supports it, it will be enabled automatically.

To check if your CPU supports the required virtualization extensions: ```egrep -c '(vmx|svm)' /proc/cpuinfo```

You should also check that "VT-X" or "Virtualization" is enabled in your BIOS settings.

Note that KVM will not be enabled if you're running under virtualization (e.g. on EC2, on in VMWare/VirtualBox/Xen).

# Run install-sdk to confirm

```meteor install-sdk android``` should now confirm that everything is correctly installed.