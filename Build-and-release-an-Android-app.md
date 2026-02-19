# Build and Release

When your app is ready for the world, you need to sign and build the final binary for the Google Play Store.

### 🔑 Signing the App

Building a release version requires a signing key. The easiest way to handle this is through Android Studio:

1.  **Open Android Module**: Right-click the `android` folder in your project and select **"Open with Android Studio"**.
2.  **Generate Signed Bundle**: Once the project loads, go to `Build > Generate Signed Bundle / APK...`.
3.  **Follow the Wizard**: Create a new keystore if you don't have one, or use an existing one to sign your app.

---

### 📦 Building via Command Line

If you have already configured your `key.properties` and build settings, you can build directly from the terminal:

**To generate an App Bundle (.aab) - Recommended for Play Store:**
```bash
flutter build appbundle
```

**To generate an APK (.apk):**
```bash
flutter build apk --release
```

---

### 📚 Useful Resources

*   [Official Flutter Guide: Deployment for Android](https://docs.flutter.dev/deployment/android#signing-the-app)
*   [Google Play Console: Upload your App](https://play.google.com/console)