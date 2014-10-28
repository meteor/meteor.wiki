### OAuth in mobile apps in local development

Meteor's OAuth2 implementation (used in the accounts-google, accounts-facebook, and accounts-meteor-developer packages, among others) does not currently work in Cordova apps when run in local development mode, except on the iOS simulator. This limitation is because you need a public Internet address to register as an authorized redirect URL with the login provider.

As a workaround, you can deploy your app and modify your app's configuration to test OAuth login on a mobile app when developing locally.

1. Run `meteor deploy <your site>.meteor.com`.
2. In a desktop browser, visit `<your site>.meteor.com`, and click "Configure <provider name> Login." Follow the instructions to create a new application with the login provider.
3. Run your app on a mobile emulator or device, using the `--mobile-server` option to point to your deployed app. For example,
```
meteor run android --mobile-server https://<your site>.meteor.com`
```
You can also use `meteor run ios`, `meteor run ios-device`, or `meteor run android-device`.

### Popup versus redirect flow

TODO