In order to build your app for iOS, you will need to have run
```sh
meteor install-sdk ios
```
and have a file called `mobile-config.js` in the root directory of your app, with at least the following contents:
```js
App.info({
  name: 'MyApp',
  description: 'An iOS app built with Meteor',
  version: '0.0.1'
});

App.icons({
  'iphone': 'resources/icons/icon-60.png',
  'iphone_2x': 'resources/icons/icon-60@2x.png'
});

App.launchScreens({
  'iphone': 'resources/splash/Default~iphone.png',
  'iphone_2x': 'resources/splash/Default@2x~iphone.png',
  'iphone5': 'resources/splash/Default-568h@2x~iphone.png'
});
```

Your app also needs to be deployed to a public server such as meteor.com, and built by invoking `meteor build` with the `--server` option pointing to that server:
```sh
meteor deploy your-desired-app-hostname.meteor.com
meteor build build-output-directory \
    --server=http://your-desired-app-hostname.meteor.com
```

Now you can open the generated Xcode project in Xcode:
```sh
cd build-output-directory/ios/project
open MyApp.xcodeproj
```

From this point on, the process for building the app archive and submitting it to the App Store is the same as it would be for any other iOS app. Please refer to [Apple's documentation](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/SubmittingYourApp/SubmittingYourApp.html) for further details.