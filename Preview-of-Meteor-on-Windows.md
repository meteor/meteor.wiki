### Status: Feature complete release candidate

Since Meteor 1.0 came out in October, we have been hard at work on supporting Windows as a first-class platform for Meteor development. We believe we are almost ready for the real release! In a few weeks, the release of Meteor 1.1 and all subsequent releases will support Windows.

### Installing the release candidate

[Install Meteor 1.1-rc.0 (March 25, 2015)](http://s3.amazonaws.com/meteor-windows/installers/1.1-rc.0/InstallMeteor.exe)

Once you have downloaded the installer, run it to install Meteor for the current user. The `meteor` command will automatically be added to your `PATH` so that you can run it from Command Prompt or PowerShell. You will need to restart your shell to get the new `PATH` value. Meteor does not support PowerShell ISE or Bash.

If this is your first time using Meteor, try the [Meteor tutorial](https://www.meteor.com/try). You can also create the Todos example app with `meteor create --example todos`.

### Reporting issues

Let us know what works and what doesn't! Report issues at [meteor/windows-preview](https://github.com/meteor/windows-preview/issues), a repository we have created to use as an issue tracker for this project.

### Extra documentation and content

- [Publishing packages with binary dependencies](https://github.com/meteor/meteor/wiki/Publishing-a-package-with-binary-dependencies-for-the-Windows-preview)
- [Advice for building cross-platform packages](https://github.com/meteor/meteor/wiki/Building-cross-platform-packages-for-Meteor)
- [Some tools to make programming on Windows nicer](https://github.com/meteor/meteor/wiki/Tools-for-a-simple-development-environment-for-Meteor-on-Windows)

### Known limitations

* Meteor mobile features are not supported.
* Meteor supports Windows 7, Windows 8.1, Windows Server 2008, and Windows Server 2012.

### Uninstalling

To uninstall Meteor, go to the Add/Remove Programs section of Control Panel, and double-click on Meteor in the list of installer programs.

### Special thanks

Thanks to Stephen Darnell and all of the contributors to the community windows port at [win.meteor.com](http://win.meteor.com/) - the work they have done already has been invaluable as a starting point for this project.

### All versions

- [Install Windows release candidate 0.3.0 (March 13, 2015)](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.3.0/InstallMeteor.exe)
- [Installer for Windows preview 0.2.8](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.2.8/InstallMeteor.exe)
- [Installer for Windows preview 0.2.0](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.2.0/InstallMeteor.exe) - Fix for `meteor deploy`, brand new installer.
- [Installer for Windows preview 0.1.7](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.7/InstallMeteor.exe) - Had broken `meteor update`, you need to use the installer to update to 0.2.0.
- [Installer for Windows preview 0.1.6](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.6/InstallMeteor.exe) - Huge speed improvements on rebuilds.
- [Installer for Windows preview 0.1.5](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.5/InstallMeteor.exe)
- [Installer for Windows preview 0.1.1.](http://s3.amazonaws.com/meteor-windows/installers/WINDOWS-PREVIEW@0.1.1/InstallMeteor.exe)
- [Installer for Windows preview 0.0.27.](http://warehouse.meteor.com/windows/install-meteor-0.0.27.exe)
- [Installer for Windows preview 0.0.10.](http://warehouse.meteor.com/windows/install-meteor-0.0.10.exe)
- [Installer for Windows preview 0.0.8.](http://warehouse.meteor.com/windows/install-meteor-0.0.8.exe)