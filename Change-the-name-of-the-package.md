# Change Package Name

The package name (formally known as the "Application ID") is the unique identifier for your app on the Google Play Store and Android devices. By default, it is set to `io.github.luisgamas.kreator_frame`. You **must** change this to your own unique name before publishing.

### 📝 How to Change the Package Name

1.  Open your terminal in the project root.
2.  Run the following command:
    ```bash
    flutter pub run change_app_package_name:main com.your.name.app
    ```
    *Replace `com.your.name.app` with your desired package name (e.g., `com.developer.mywallpapers`).*

---

### ⚠️ Important: Additional Manual Steps Required

The automated tool moves the `MainActivity.kt` file, but certain custom files like `WallpapersNativeServices.kt` must be moved manually to avoid compilation errors.

1.  **Move the File**:
    Locate `WallpapersNativeServices.kt` at:
    `android/app/src/main/kotlin/io/github/luisgamas/kreator_frame/WallpapersNativeServices.kt`
    
    Move it to your new directory:
    `android/app/src/main/kotlin/[your]/[new]/[package]/WallpapersNativeServices.kt`

2.  **Update the Package Declaration**:
    Open the moved `WallpapersNativeServices.kt` file and update the first line:
    ```kotlin
    package io.github.luisgamas.kreator_frame // ❌ Change this
    ```
    To your new package name:
    ```kotlin
    package com.your.name.app // ✅ Match the one used in the command
    ```

3.  **Cleanup**:
    Once the file is moved and updated, you can safely delete the old empty directory structure (`io/github/luisgamas/kreator_frame/`).

---

> [!NOTE]
> For more information on the tool used, visit [change_app_package_name on pub.dev](https://pub.dev/packages/change_app_package_name).
