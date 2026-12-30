# Panel Blur

Customize the appearance of the One UI Quick Panel and notifications with blur, opacity, color, and animation controls.

**Panel Blur** is an LSPosed module designed to customize elements of Samsung's system interface. It works together with a companion KernelSU module that enables the AOSP blur-related system properties required by Panel Blur.

## 📸 Screenshots

Explore the app interface and see examples of the effect applied to One UI.

<p align="center">
  <img src="screenshots/configuracoes.jpg" alt="Panel Blur app settings screen" width="32%">
  <img src="screenshots/painel-rapido.jpg" alt="One UI Quick Panel with the Panel Blur effect" width="32%">
  <img src="screenshots/notificacoes.jpg" alt="One UI notification panel with the Panel Blur effect" width="32%">
</p>

## ✨ Features

- Adjust blur intensity and appearance.
- Quick blur presets: soft, balanced, and intense.
- Opacity controls for supported elements.
- Animation options for panel and notification elements.
- Theme customization, including AMOLED mode and color palettes.
- App interface available in Brazilian Portuguese, English, and Spanish.
- Back up and restore preferences using a JSON file.
- Diagnostics screen with status updates and technical report copying.
- Customization center and independent reset options.

## 📦 Required components

Panel Blur uses two complementary modules. **Both components are required for the intended blur functionality**:

| Component | Platform | Purpose | Version |
| --- | --- | --- | --- |
| Panel Blur | LSPosed | Main module and settings app; applies the One UI customizations. | 1.0 |
| Panel Blur Props | KernelSU | Provides the AOSP blur-related Android system properties required by Panel Blur. | v1.0 |

The KernelSU companion module has the ID `panelblur_props`. Its `system.prop` file defines these properties:

- `ro.sf.blurs_are_expensive=0`
- `ro.surface_flinger.supports_background_blur=1`
- `persist.sys.sf.disable_blurs=0`

A compatible KernelSU environment is required for **Panel Blur Props**, and a compatible LSPosed environment is required for **Panel Blur**. The companion module does not replace the LSPosed module; install both components.

## 📱 Compatibility

| Item | Information |
| --- | --- |
| Tested device | Samsung Galaxy A34 5G |
| Tested software | One UI 9.0 / Android 17 |
| Declared minimum Android version | Android 12 (API 31) |
| Main module platform | LSPosed / Xposed API |
| Main module scope | System UI (`com.android.systemui`) |
| Panel Blur module version | 1.0 |
| Panel Blur app version | 1.0 |
| Panel Blur Props version | v1.0 |

**Important:** so far, testing has been reported only on a Samsung Galaxy A34 5G running One UI 9.0 and Android 17. Other Samsung devices running the same One UI version may work, but compatibility has not yet been confirmed. Behavior may vary depending on the device model and System UI version. KernelSU and LSPosed compatibility also depends on the device and its software environment.

Modifying system properties and the system interface may cause instability. Make sure you know how to disable or remove the modules if needed.

## 📥 Installation

Download **both files** attached to the same release: the Panel Blur APK and the Panel Blur Props ZIP.

1. Open the KernelSU manager and install the **Panel Blur Props** ZIP as a KernelSU module.
2. Reboot the device so the system properties can be applied.
3. Install the **Panel Blur** APK.
4. Open LSPosed and enable the **Panel Blur** module.
5. Make sure the **System UI (`com.android.systemui`)** scope is selected.
6. Restart System UI or reboot the device if necessary.
7. Open the Panel Blur app and adjust the available settings.

Menu names and locations may vary depending on your KernelSU and LSPosed versions. If a change is not applied, check the module's **Diagnostics** screen.

## 🚀 Downloads

Published versions are available on the:

**[Releases page](../../releases)**

Download both assets from the same release:

- **Panel Blur APK** — the LSPosed module and settings app.
- **Panel Blur Props ZIP** — the companion KernelSU module.

Check the release notes for changes and compatibility information. Do not install only one of the two components if you want the intended blur functionality.

## 🧰 Building

This project uses Gradle Kotlin DSL, the Android Gradle Plugin, Kotlin, and Jetpack Compose.

1. Clone the repository:
   ```bash
   git clone https://github.com/arisson09/panel-blur.git
   cd panel-blur
   ```
2. Open the project in Android Studio with the Android SDK configured.
3. Wait for Gradle sync to finish.
4. Build an APK using **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The debug APK is usually generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

To distribute a release build, generate and test a signed release APK. Updates must use the same signing key as the previously installed version.

The project's signing configuration reads the following environment variables:

- `PAINEL_KEYSTORE`
- `PAINEL_STORE_PASS`
- `PAINEL_KEY_PASS`

**Never commit your keystore, passwords, or signing credentials to the repository.**

## 🏷️ Publishing a GitHub Release

1. Push the project code to your repository.
2. Open **Releases** on GitHub.
3. Click **Draft a new release**.
4. Create or select a tag for the release.
5. Add a title, such as `Panel Blur v1.0`.
6. Write the release notes and mention any compatibility changes.
7. Attach both release files in the Assets area:
   - The signed **Panel Blur APK**.
   - The **Panel Blur Props ZIP** for KernelSU.
8. Review the information and click **Publish release**.

Do not attach signing files or passwords. Keep the APK and companion ZIP versions clearly identified in the release notes.

## 🔐 Backup and privacy

Preference backups are created locally using the Android document picker. According to the current implementation, settings are not sent to servers. The JSON file includes the app preferences, including the selected language. Only import backup files you trust.

## 🐛 Issues and feedback

When reporting an issue, include the following information whenever possible:

- Device model.
- Android and One UI versions.
- KernelSU version.
- LSPosed version.
- Panel Blur version/tag.
- Panel Blur Props version.
- Description of the issue and the technical report from the **Diagnostics** screen.

Avoid sharing personal information or files containing data you do not intend to make public.

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See the [`LICENSE`](LICENSE) file for the full license text.

---

<p align="center">
  Made to customize the One UI experience.
</p>
