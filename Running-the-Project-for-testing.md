# Running the Project for Testing

Before publishing your app, it is crucial to test it on a real device or emulator to verify all configurations and visual elements.

### ⚡ Quick Start (VS Code)

1. Open `lib/main.dart`.
2. Press **F5** to start debugging.

---

### 📱 Testing on a Physical Device

1. **Enable Debugging**: Connect your Android device via USB and ensure **USB Debugging** is enabled in Developer Options.
2. **Verify Connection**: Open your terminal and run:
   ```bash
   flutter devices
   ```
3. **Run App**:
   ```bash
   flutter run
   ```

---

### 💻 Testing on an Emulator

1. **Launch AVD**: Open Android Studio, go to **Virtual Device Manager**, and start your preferred emulator.
2. **Verify Connection**: Ensure the emulator appears in the output of:
   ```bash
   flutter devices
   ```
3. **Run App**:
   ```bash
   flutter run
   ```

---

### 🛠️ Troubleshooting

*   **Dependencies**: If you encounter errors, try running `flutter pub get` again.
*   **Environment**: Ensure your `.env` file is present and correctly configured as described in [Editing the Project](Editing-the-Project).
