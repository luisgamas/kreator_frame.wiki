
> [!TIP]
> _After each change you make be sure to save your progress, you can use CTRL + S to make or from your editor menu._


### Variables:

> [!IMPORTANT]
> Before starting the project it is necessary to provide the environment variables, without this the project will not compile. ***In case you don't want to add wallpapers to your app or any social network just change the link you see there for the word NA***.

#### JSON Example

To add the wallpapers you need to do it in a JSON format suitable for the project, for this you can use as an example this format

```
{
  "wallpapers": [
    {
      "name": "Fantasy Fall Nature Scenery with Small House and a Tree",
      "author": "Viktor Hanacek",
      "url": "https://i0.wp.com/picjumbo.com/wp-content/uploads/fantasy-fall-nature-scenery-with-small-house-and-a-tree-free-photo.jpg?w=2210&quality=100",
      "copyright": "Made with ♥ in 2013-2024 picjumbo, a project by Viktor Hanacek."
    },
    {
      "name": "Church of Saint John in Ranui, Italy Free Photo",
      "author": "Viktor Hanacek",
      "url": "https://i0.wp.com/picjumbo.com/wp-content/uploads/church-of-saint-john-in-ranui-italy-free-photo.jpg?w=2210&quality=100",
      "copyright": "Made with ♥ in 2013-2024 picjumbo, a project by Viktor Hanacek."
    }
  ]
}
```


 - Copy the `.env.template` file and paste into the same path
 - Rename the file to `.env`
 - Aggregates the required data in each variable
 - Go to -> `android/app/src/main/res/values/config.xml` and add your app data ***(This data is necessary for the Kustom Engine app to be able to display the name of your app and a short description)***
