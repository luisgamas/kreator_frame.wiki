# Adding Widgets and Wallpapers

To showcase your Kustom creations in the dashboard, you must place your exported files in the specific asset directories within the project.

### 📁 Directory Paths

Place your exported files in the following path:
`android/app/src/main/assets/`

Inside that directory, use the following subfolders:
*   **KWGT (Widgets)**: Add your `.kwgt` files to the `widgets/` folder.
*   **KLWP (Wallpapers)**: Add your `.klwp` files to the `wallpapers/` folder.

---

### ⚠️ Important Notes

*   **Cleanup**: If you only plan to provide one type of content (e.g., only widgets), you should delete the sample files included in the project but **keep the parent folders** (`widgets/` or `wallpapers/`).
*   **Exporting**: Ensure your widgets/wallpapers are exported from the Kustom app before moving them to these folders.

> [!WARNING]
> Do not delete the `widgets` or `wallpapers` folders themselves. The app expects these directories to exist, even if they are empty.