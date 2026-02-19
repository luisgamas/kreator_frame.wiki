# Editing the Project

Once you have the project set up, follow these steps to configure your personal data, API links, and dashboard settings.

### 🔑 Environment Variables (.env)

The project uses environment variables to manage sensitive data and external links. **The project will not compile without a valid `.env` file.**

1.  **Locate the Template**: Find the `.env.template` file in the project root.
2.  **Create your .env**: Copy and paste `.env.template` in the same directory and rename the copy to `.env`.
3.  **Fill the Data**: Open the `.env` file and provide your information for each variable.

    > [!TIP]
    > If you don't want to include a specific social network or wallpaper source, set its value to `NA`.

---

### 🖼️ Wallpaper JSON Format

If you are hosting your own wallpapers, they must be formatted in a specific JSON structure. Here is an example of how each entry should look:

```json
{
  "wallpapers": [
    {
      "name": "Fantasy Fall Nature Scenery",
      "author": "Viktor Hanacek",
      "url": "https://example.com/image1.jpg",
      "copyright": "© 2024 Your Project Name"
    },
    {
      "name": "Mountain Landscape",
      "author": "Author Name",
      "url": "https://example.com/image2.jpg",
      "copyright": "© 2024 Your Project Name"
    }
  ]
}
```

---

### ⚙️ Kustom Engine Configuration

To ensure the Kustom Engine (KWGT/KLWP) correctly identifies your app, you must update the configuration file:

1.  Navigate to: `android/app/src/main/res/values/config.xml`.
2.  Update the fields with your app's name and description. This ensures that when users use your widgets, they see your branding in the Kustom app.

---

> [!TIP]
> Use `Ctrl + S` frequently to save your changes in VS Code.
