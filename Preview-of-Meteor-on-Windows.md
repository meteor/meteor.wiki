Since Meteor 1.0 came out in October, we have been hard at work on supporting Windows as a first-class platform for Meteor development. We will be releasing new previews of Windows support frequently until there is feature parity with the OSX and Linux versions. [Sign up for the windows mailing list](https://www.meteor.com/install#windows) or come to this page to get updates.

### Downloading the preview

[Install Windows preview 0.2.0 (March 4, 2015)](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.2.0/InstallMeteor.exe)

Once you have downloaded the installer, run it to install Meteor for the current user. The `meteor` command will automatically be added to your `PATH` so that you can run it from Command Prompt or PowerShell. Keep in mind you will need to restart your shell for the new `PATH` value to come into effect).

If this is your first time using Meteor, try the [Meteor tutorial](https://www.meteor.com/try). You can also create the Todos example app with `meteor create --example todos`.

### Things to try

1. Running your existing apps on Windows.
2. Collaborating with users on Mac and Linux. If you both use the `WINDOWS-PREVIEW` release, everything should work like a charm - this release should be compatible with all platforms.

### Reporting issues

Let us know what works and what doesn't! Report issues at [meteor/windows-preview](https://github.com/meteor/windows-preview/issues), a repository we have created to use as an issue tracker for this project.

### Extra documentation and content

- [Publishing packages with binary dependencies](https://github.com/meteor/meteor/wiki/Publishing-a-package-with-binary-dependencies-for-the-Windows-preview)
- [Advice for building cross-platform packages](https://github.com/meteor/meteor/wiki/Building-cross-platform-packages-for-Meteor)
- [Some tools to make programming on Windows nicer](https://github.com/meteor/meteor/wiki/Tools-for-a-simple-development-environment-for-Meteor-on-Windows)

### Known limitations

* Meteor mobile features are not supported.
* The Meteor command line tool doesn't run in PowerShell ISE, but it works fine in regular PowerShell.
* Meteor for Windows supports Windows 7, Windows 8.1, Windows Server 2008, and Windows Server 2012.

### Uninstalling

To uninstall Meteor, go to the Add/Remove Programs section of Control Panel, and double-click on Meteor in the list of installer programs.

### Special thanks

Thanks to Stephen Darnell and all of the contributors to the community windows port at [win.meteor.com](http://win.meteor.com/) - the work they have done already has been invaluable as a starting point for this project.

### All versions

- [Installer for Windows preview 0.2.0](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.2.0/InstallMeteor.exe) - Fix for `meteor deploy`, brand new installer.
- [Installer for Windows preview 0.1.7](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.7/InstallMeteor.exe) - Had broken `meteor update`, you need to use the installer to update to 0.2.0.
- [Installer for Windows preview 0.1.6](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.6/InstallMeteor.exe) - Huge speed improvements on rebuilds.
- [Installer for Windows preview 0.1.5](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.5/InstallMeteor.exe)
- [Installer for Windows preview 0.1.1.](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.1/InstallMeteor.exe)
- [Installer for Windows preview 0.0.27.](http://warehouse.meteor.com/windows/install-meteor-0.0.27.exe)
- [Installer for Windows preview 0.0.10.](http://warehouse.meteor.com/windows/install-meteor-0.0.10.exe)
- [Installer for Windows preview 0.0.8.](http://warehouse.meteor.com/windows/install-meteor-0.0.8.exe)