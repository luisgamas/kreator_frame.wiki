> [!IMPORTANT]
> I recommend using .png images for your app icons, this ensures good quality of the app icon.

By default the application needs 3 slightly different icons (512 x 512 px) to display them correctly both in the Google Play Store and in the phone launcher, these icons are located in the folder `assets/logo/`, ***for the app to take your icons correctly make sure you replace the existing icons with the new icons using exactly the same name.***

1. Replace the `app_logo.png` icon with your new icon, I recommend using a solid colour background, this will be used inside the app and will be visible every time you start the app.
2. Replace the `app_icon.png` icon with your new icon without background, this will be the basis for the icon displayed by the launcher. 
3. Go to -> https://icon.kitchen.
   - Change the icon type to **image** and select your icon without background.
   - Select and configure your icon to your liking and select **download**.
   - Go to your download directory and extract the compressed file with your new icon.
   - Go into the folder of the extracted file, then go into the **android** folder and replace the name of the **play_store_512** icon with **app_icon_foreground**.
4. Now you can replace the `app_icon_foreground.png` icon ***with your new icon***.

To change the application icon you must make sure you have the images correctly placed and named as indicated in previous steps, otherwise it will not come out as expected.

After setting up the configuration, all that is left to do is run the package.
```
flutter pub get
flutter pub run flutter_launcher_icons
```
> [!NOTE]
> More info -> https://docs.flutter.dev/deployment/android or -> https://pub.dev/packages/flutter_launcher_icons 