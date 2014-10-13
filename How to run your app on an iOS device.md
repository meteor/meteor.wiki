You can always run `meteor run ios` to launch your iOS app in an emulator, but if you want to run the app on a physical device, a few more steps are necessary:

1. Make sure the device is connected to your computer via USB cable.
1. Connect the device to a wifi network that allows communication with the application server.
1. Run `meteor run ios-device` to open your project in Xcode.
1. Follow [Apple's instructions](https://developer.apple.com/library/mac/documentation/IDEs/Conceptual/AppDistributionGuide/LaunchingYourApponDevices/LaunchingYourApponDevices.html) to ensure your app is correctly code signed and provisioned for running on an iOS device.
1. The same instructions will show you how to select your device as a destination scheme and run the app from Xcode.

