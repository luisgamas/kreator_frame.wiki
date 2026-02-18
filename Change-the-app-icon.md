> [!IMPORTANT]
> I recommend using .png images for your app icons, this ensures good quality of the app icon.

By default, the app requires an icon (512 x 512 pixels) to display correctly in both the Google Play Store and the phone launcher, this icon is located in the `assets/logo/` folder, ***for the app to take your icons correctly make sure you replace the existing icons with the new icons using exactly the same name.***

1. Go to -> https://icon.kitchen.
   - Change the icon type to **image** and select your icon.
   - Select and configure your icon to your liking and select **download**. I recommend using a solid color background, as it will be used within the app, on the phone launcher, and will be visible every time you launch it.
   - Go to your download directory and extract the compressed file with your new icon.
   - Go into the folder of the extracted file, then go into the **android** folder and replace the name of the **play_store_512** icon with **app_logo**.
2. Replace the `app_logo.png` icon ***with your new icon***.

To change the application icon you must make sure you have the images correctly placed and named as indicated in previous steps, otherwise it will not come out as expected.

After setting up the configuration, all that is left to do is run the package.
```
flutter pub get
flutter pub run flutter_launcher_icons
```
> [!NOTE]
> More info -> https://docs.flutter.dev/deployment/android or -> https://pub.dev/packages/flutter_launcher_icons 