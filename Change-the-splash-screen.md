# Change Splash Screen

The splash screen is the initial screen displayed while the app is loading. It uses the assets defined in your configuration to create a consistent launch experience.

### ⚙️ How to Update the Splash Screen

1.  **Verify Assets**: Ensure you have updated your icons and logos in the `assets/` folder as described in the [App Icon configuration](Change-the-app-icon).
2.  **Generate Splash Screen**: Run the following command in your terminal:
    ```bash
    dart run flutter_native_splash:create
    ```

---

### 💡 Note

> [!NOTE]
> This command reads the configuration from `pubspec.yaml` or a separate splash config file to generate the native Android code required for the splash screen. For more advanced customization, visit the [flutter_native_splash package](https://pub.dev/packages/flutter_native_splash).
