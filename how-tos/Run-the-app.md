## How to: Run the app

### Build an APK for the default flavor

After cloning the repo, move to the folder in the command line and execute `./build_apk`.
This will generate an APK in `build\app\outputs\apk\sc\release`.

### Build for other flavors / other platforms

1. Run `flutter pub get` (if Flutter's VS Code plugin hasn't done so already)
2. Run `flutter pub run build_runner build`
3. Run `flutter pub run intl_utils:generate` (or use the [Flutter Intl][flutter-intl] extension in VS Code)
4. Ensure your device is connected.
4. The default flavor is `sc`. For other flavors, run the predefined launch-config or `flutter run --flavor=<flavor>` in your console

[flutter-intl]: https://marketplace.visualstudio.com/items?itemName=localizely.flutter-intl
