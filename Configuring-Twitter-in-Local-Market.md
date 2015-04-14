[Local Market](https://github.com/meteor/meteor/tree/devel/examples/localmarket) is an example application showing Meteor's cross-platform (Android, iOS and Web) capabilities. By default, it comes configured with credentials for a shared Twitter app. You can also use credentials for your own Twitter application. Here's how:

1. Register your application on Twitter:
  1. Sign in and create your app on [https://dev.twitter.com/apps/new](Twitter's App Dashboard)
  2. Set Callback URL to anything, but don't keep it blank. (Meteor apps use OAuth 1.0a, which doesn't require setting this field)
  3. In the "Settings" tab, enable "Allow this application to be used to Sign in with Twitter"
  4. In the "Permissions" tab, give the app "Read and Write" access.

2. Configure your Twitter credentials in your Meteor app:
  1. Go to the "Keys and Access Tokens" tab.
  2. Create a `settings.json` file that **won't be in source control** with the following contents:

  ```js
  {
    "twitter": {
      "consumerKey": "<Copy value from Consumer Key (API Key)>",
      "secret": "<Consumer Secret (API Secret)>"
    }
  }
  ```

3. Now you can run or deploy your copy of Local Market with the `--settings path/to/settings.json` option.