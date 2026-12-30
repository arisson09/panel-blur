# Panel Blur

Customize the appearance of the One UI Quick Panel and notifications with blur, opacity, color, and animation controls.

**Panel Blur** is an LSPosed module designed to customize elements of Samsung's system interface.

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

## 📱 Compatibility

| Item | Information |
| --- | --- |
| Tested device | Samsung Galaxy A34 5G |
| Tested software | One UI 9.0 / Android 17 |
| Declared minimum Android version | Android 12 (API 31) |
| Platform | LSPosed / Xposed API |
| Module scope | System UI (`com.android.systemui`) |
| Module version | 1.0 |
| App version | 1.0 |

**Important:** so far, testing has been reported only on a Samsung Galaxy A34 5G running One UI 9.0 and Android 17. Other Samsung devices running the same One UI version may work, but compatibility has not yet been confirmed. Behavior may vary depending on the device model and System UI version.

This project is an LSPosed module, not a standalone app that applies the effect by itself. A compatible LSPosed environment is required, and the module must be enabled for the correct scope. Modifying the system interface may cause instability; make sure you know how to disable the module if needed.

## 📥 Installation

1. Download the APK from the **Releases** section of this repository.
2. Install the APK on your device.
3. Open LSPosed and enable the **Panel Blur** module.
4. Make sure the **System UI (`com.android.systemui`)** scope is selected.
5. Restart System UI or reboot the device if necessary.
6. Open the module app and adjust the available settings.

Menu names and locations may vary depending on your LSPosed version. If a change is not applied, check the module's **Diagnostics** screen.

## 🚀 Downloads

Published versions and their APK files are available on the:

**[Releases page](../../releases)**

We recommend downloading the APK attached to the latest release. Check the release notes for changes and compatibility information.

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
4. Create or select a tag, for example `v1.0.0`.
5. Add a title, such as `Panel Blur v1.0.0`.
6. Write the release notes.
7. Attach the signed APK in the Assets area.
8. Review the information and click **Publish release**.

Do not attach signing files or passwords.

## 🔐 Backup and privacy

Preference backups are created locally using the Android document picker. According to the current implementation, settings are not sent to servers. The JSON file includes the app preferences, including the selected language. Only import backup files you trust.

## 🐛 Issues and feedback

When reporting an issue, include the following information whenever possible:

- Device model.
- Android and One UI versions.
- LSPosed version.
- Panel Blur version/tag.
- Description of the issue and the technical report from the **Diagnostics** screen.

Avoid sharing personal information or files containing data you do not intend to make public.

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

You may use, study, modify, and redistribute this project under the terms of the GPL-3.0. If you distribute a modified version, you must license the covered work under GPL-3.0 and provide the corresponding source code in accordance with the license terms. Changes made and kept private do not, by themselves, have to be published.

See the [`LICENSE`](LICENSE) file in the repository root or read the [full GPL-3.0 license text](https://www.gnu.org/licenses/gpl-3.0.en.html).

---

<p align="center">
  Made to customize the One UI experience.
</p>
