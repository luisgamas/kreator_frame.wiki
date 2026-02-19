# Change App Icon

Branding your application with a custom icon is essential. The project uses a tool to automate the generation of all necessary icon sizes for Android.

### 🎨 Preparing the Icon

1.  **Generate Assets**:
    *   Visit [Icon Kitchen](https://icon.kitchen).
    *   Upload your image (ensure it is at least **512x512 pixels** for high quality).
    *   Download the generated ZIP file.
2.  **Rename & Replace**:
    *   Extract the ZIP file.
    *   In the extracted folder, go to the `android` directory and find the `play_store_512.png` file.
    *   Rename it to `app_logo.png`.
    *   Replace the existing `app_logo.png` inside your project's `assets/logo/` folder.

---

### ⚙️ Generating Icons

Once you have replaced the source image, run these commands in your terminal:

```bash
flutter pub get
flutter pub run flutter_launcher_icons
```

---

### 💡 Pro Tips

> [!IMPORTANT]
> Always use **.png** format for your icons to ensure transparency and high resolution. We recommend using a solid background color as it integrates better with many Android launchers.

> [!NOTE]
> For more information, visit the [Flutter Deployment Guide](https://docs.flutter.dev/deployment/android) or the [flutter_launcher_icons package](https://pub.dev/packages/flutter_launcher_icons).