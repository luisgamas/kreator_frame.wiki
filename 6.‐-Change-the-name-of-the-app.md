By default the name of the app (the name visible in the launcher) is `Kreator Frame`, this name must be changed in order to publish your app in the Google Play Store.

To change the name of the application you must execute the following command
> [!WARNING]
> Don't use a name that's too big or it could overwhelm the design of the app.
```
flutter pub run rename_app:main all="My App Name"
```
Where ```My App Name``` is the new name for the app

> [!NOTE]
> More info -> https://pub.dev/packages/rename_app