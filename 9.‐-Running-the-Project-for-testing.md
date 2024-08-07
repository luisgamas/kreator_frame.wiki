> [!TIP]
> The easiest way to test the app is to open the `main.dart` file in `lib/` then press F5.

Before publishing your app you must verify that all the configuration has been done correctly, for that you can test your app in debug mode and verify that everything you just configured is according to what you require, to do this follow these steps:

 - Navigate to the project directory in the terminal within Visual Studio Code.
 - Run `flutter pub get` to ensure all dependencies are up to date.
 - **Testing on a Physical Device:**
   - ***Connect your device*** via USB and ensure USB debugging is enabled.
   - Run `flutter devices` in the terminal to ensure your device is detected.
   - Start the app with `flutter run`.
 - **Testing on a Virtual Device (Emulator):**
   - ***Open Android Studio*** and go to the ***AVD Manager***.
   - Create a new virtual device or select an existing one.
   - Start the virtual device.
   - Run `flutter devices` in the terminal to ensure your device is detected.
   - Start the app with `flutter run`.
