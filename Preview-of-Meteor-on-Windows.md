Since Meteor 1.0 came out in October, we have been hard at work on supporting Windows as a first-class platform for Meteor development. We will be releasing new previews of Windows support frequently until there is feature parity with the OSX and Linux versions. [Sign up for the windows mailing list](https://www.meteor.com/install#windows) or come to this page to get updates.

### Downloading the preview

[Click here to download the installer for Windows preview 0.0.10.](http://warehouse.meteor.com/windows/install-meteor-0.0.10.exe)

Once you have downloaded the installer, run it to install Meteor for the current user. The `meteor` command will automatically be added to your `PATH` so that you can run it from Command Prompt or any other shell.

If this is your first time using Meteor, try the [Meteor tutorial](https://www.meteor.com/try). You can also create the Todos example app with `meteor create --example todos`.

### Reporting issues

Help us test the previews by running your apps and letting us know what works and what doesn't! Report issues at [meteor/windows-preview](https://github.com/meteor/windows-preview/issues), a repository we have created to use as an issue tracker for this project.

### Known limitations

* At the moment, the version installed is pinned to a specific Meteor release (`WINDOWS-PREVIEW@0.0.8`). `meteor update`  can't be used. This means that apps that have been intentionally pinned to older Meteor releases will potentially not work.
* `meteor deploy` doesn't work yet, but you should be able to deploy an app created on Windows from a Linux or OSX machine.
* Some commands in `meteor admin` don't work.

### Uninstalling

Meteor installs files in your Local AppData directory (`HOME\AppData\Local`). To uninstall Meteor, simply delete the `.meteor` directory there. Meteor also adds itself to your `PATH` environment variable so that it can be called directly from the command line. You can use the *Environment Variable Editor* to remove this setting. See http://www.7tutorials.com/simple-questions-what-are-environment-variables

### Special thanks

Thanks to Stephen Darnell and all of the contributors to the community windows port at [win.meteor.com](http://win.meteor.com/) - the work they have done already has been invaluable as a starting point for this project.

### Previous versions

[Installer for Windows preview 0.0.8.](http://warehouse.meteor.com/windows/install-meteor-0.0.8.exe)