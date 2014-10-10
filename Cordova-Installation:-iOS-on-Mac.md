In order to target iOS from a Mac, you will need Xcode.

## Key steps:

* Install Xcode
* Launch Xcode, read and agree to the license agreement


<a name="xcode"></a>
## Install Xcode from the App Store

1. Open the App Store from the Apple menu

![Open the App Store](images/screenflows/install-xcode/1-open-app-store.png)

2. Type "xcode" into the search box in the upper right and hit enter.

![Find Xcode](images/screenflows/install-xcode/2-find-xcode.png)

3. Click the install button to begin the Xcode installation.

![Find Xcode](images/screenflows/install-xcode/3-install-xcode.png)

Xcode is now installing. This may take a while. There is a progress bar in the Launchpad icon in the Dock.

Proceed to the next step once Xcode is installed. You will see the status in the App Store change from "Installing" to "Installed" when the process is complete.

<a name="xcode-license"></a>
## Agree Xcode license

Open the Xcode application (launching it from spotlight is probably easiest), agree the license and then quit.

# Run install-sdk to confirm

```meteor install-sdk ios``` should now confirm that everything is correctly installed.
