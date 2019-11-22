## Quickstart

* Connect a physical device or start an Android emulator. Check the device is running with `adb devices` (if the adb daemon is not running, start it with `adb start-server`).
* Run `react-native run-android` (`react-native run-android && react-native log-android` for logging).

## Building an APK

* To build mSupply Mobile from source, you will need a signing key from a Sussol insider.
* Copy or move the release key to the `./android/app` directory, e.g. `mv my-release-key.keystore ./android/app`.
* Run `yarn install && ./android/gradlew assembleRelease`.
* The built APK can be found at `android/app/build/outputs/apk/app-release.apk`.
* For more information, see the official React Native documentation for [generating signed APKs](https://facebook.github.io/react-native/docs/signed-apk-android.html).