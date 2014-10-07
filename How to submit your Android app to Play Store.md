1. Make sure your app has the android platform added (by running `meteor add-platform android`)
2. Run `meteor build --directory <BUNDLE DIRECTORY> --server <REMOTE SERVER>`
3. cd `<BUNDLE DIRECTORY>/android`
4. Have you already created a key store for this app? If not:
4.1. This file is very important! Without it you will never be able to update your Android app! Make sure to keep it in a backed-up, secure place.
4.2. Run `keytool -genkey -v -keystore <PATH TO KEY STORE> -alias myapp -keyalg RSA -keysize 2048 -validity 10000`
5. Run `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore <PATH TO KEY STORE> unaligned.apk myapp`
6. Run `~/.meteor/android_bundle/android-sdk/build-tools/20.0.0/zipalign -v 4 unaligned.apk production.apk` 
7. Congratulations! You can now submit `production.apk` to Play Store by visiting https://play.google.com/apps/publish