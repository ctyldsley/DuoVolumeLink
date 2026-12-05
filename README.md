# Duo Volume Link

[简体中文](README.zh-CN.md) · English

[![Android CI](https://github.com/ctyldsley/DuoVolumeLink/actions/workflows/android.yml/badge.svg)](https://github.com/ctyldsley/DuoVolumeLink/actions/workflows/android.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)](#editions)

Duo Volume Link is an open-source volume controller for dual-screen handhelds: the Retroid Pocket Duo / Duo Lite and the AYN Thor. It routes the hardware volume keys to the primary screen, the secondary screen, or both screens at a linked relative level.

It is a fork of [Thor Volume Link](https://github.com/pth2000/ThorVolumeLink) by pth2000, adapted so it installs and runs on the Android 15/16 firmware of the Retroid Pocket Duo family.

## Retroid Pocket Duo status

The Lite edition is **confirmed working on a Retroid Pocket Duo** running Android 16 (firmware `RPDuo_V1.0.0.108_20261018`), installed through adb as described in [Installing on a Retroid Pocket Duo](#installing-on-a-retroid-pocket-duo). On that device:

- The lower-screen volume is stored in `Settings.System: secondary_screen_volume_level`, the same key and 0-15 range as on the AYN Thor, and writing it changes the volume audibly.
- Secondary and Linked modes control the lower-screen volume from the hardware volume keys.
- `Settings.System: focus_change` exists and its parity tracks the focused screen, as on the Thor.

Not yet confirmed: the Standard edition (Shizuku or Root) on the Duo, Follow focus mode in everyday use, and the Retroid Pocket Duo Lite (Android 15). Standard is expected to work with Shizuku, because the same `settings put` shell write it relies on was tested over adb on the device above.

If the secondary volume shows as unavailable on your device, open **About**, tap the version seven times, then open **Settings → Developer tools** and use **Copy report**. The report lists the device model, Android version and every volume/screen-related `Settings.System` key the firmware exposes; attach it to an issue so the right key can be added.

Changes from upstream:

- Separate package names, so it installs alongside Thor Volume Link
- Standard edition opts out of Android 15+ forced edge-to-edge so the UI is not drawn under the system bars
- Developer tools report includes a device and settings probe
- Step-by-step install guide for the Retroid Pocket Duo (see below)

## Installing on a Retroid Pocket Duo

There are two ways to install it. If you have a computer to hand, use the first one - it's the one confirmed working on the Duo, and you only have to do it once.

### Option 1: Lite, using a computer (recommended)

Tapping the Lite APK on the Duo won't work - Android will say "App not installed as app isn't compatible". That's a block Android 15/16 puts on apps built the way Lite needs to be built, so it has to be installed from a computer with a free Google tool called adb. It takes about 10 minutes the first time.

You'll need a Windows PC or Mac and a USB cable that carries data (some cables only charge).

**On the Duo**

1. Open **Settings**, search for **Build number** and tap it 7 times until it says you're a developer.
2. Go back to **Settings**, search for **USB debugging** and turn it on.

**On your computer**

3. Download **SDK Platform-Tools** for your computer from [Google's download page](https://developer.android.com/tools/releases/platform-tools) and unzip it. You'll get a folder called `platform-tools`.
4. Download `DuoVolumeLink-v0.2.5-lite.apk` from the [latest release](https://github.com/ctyldsley/DuoVolumeLink/releases/latest) and move it **into that `platform-tools` folder**. The APK goes on your computer, not the Duo.
5. Plug the Duo into your computer.
6. Open a terminal in the `platform-tools` folder:
   - **Windows:** open the folder, hold **Shift**, right-click an empty space and choose **Open in Terminal** (or **Open PowerShell window here**).
   - **Mac:** open **Terminal**, type `cd ` (with a space after it), drag the `platform-tools` folder into the window and press **Enter**.
7. Check the computer can see the Duo by typing this and pressing **Enter**:

   ```
   ./adb devices
   ```

   A pop-up will appear on the Duo asking to allow USB debugging - tick **Always allow** and tap **Allow**. Run the command again and you should see your Duo listed with the word `device` next to it.
8. Install the app:

   ```
   ./adb install --bypass-low-target-sdk-block DuoVolumeLink-v0.2.5-lite.apk
   ```

   When it says `Success`, you're done with the computer. If you downloaded a newer version, type `DuoV` and press **Tab** and the file name will fill itself in.

**Back on the Duo**

9. Open **Duo Volume Link**. Android shows a one-off "built for an older version of Android" message - that's expected, just carry on.
10. Allow the **modify system settings** permission when asked.
11. Turn on the app's key service in **Settings → Accessibility**.
12. Pick a mode on the main screen.

You can turn USB debugging back off now if you like. The app keeps working after reboots and doesn't need the computer again.

**If something goes wrong**

| You see | What to do |
| --- | --- |
| `adb is not recognized` or `command not found` | Make sure the command starts with `./` and the terminal is open in the `platform-tools` folder. |
| No devices listed, or `unauthorized` | Check the Duo for the "Allow USB debugging" pop-up. If nothing shows, try another cable or USB port. |
| `No such file` or `failed to stat` | The APK isn't in the `platform-tools` folder, or the name doesn't match. Use the **Tab** trick from step 8. |

### Option 2: Standard, no computer needed

The Standard edition installs by just tapping the APK, but it needs the free [Shizuku](https://shizuku.rikka.app/) app running to change the lower-screen volume. Shizuku is set up on the device itself using Wireless debugging - follow the guide inside the Shizuku app.

1. Install Shizuku and start it by following its in-app instructions.
2. Download and tap `DuoVolumeLink-v0.2.5-standard.apk` from the [latest release](https://github.com/ctyldsley/DuoVolumeLink/releases/latest) to install it.
3. Open Duo Volume Link, choose Shizuku and grant it permission.
4. Turn on the app's key service in **Settings → Accessibility**, then pick a mode.

Standard hasn't been confirmed on the Duo yet, so if you try it, open an issue and let us know how it went. Shizuku needs starting again after each reboot unless your device is rooted.

## Features

- Primary, secondary, linked, and follow-focus volume-key modes
- Direct control and proportional synchronization of the secondary-screen volume, or linked adjustment that keeps a manually set volume balance
- Optional automatic following for primary-volume changes made through Android or other apps
- Optional hardware-key mode switching with configurable key behavior and a selectable rotation of modes
- Live primary and secondary volume status

## Volume modes

| Mode | Volume-key behavior |
| --- | --- |
| Primary | Keeps Android's native volume-key behavior, adjusts only the primary media volume, and shows the system volume panel. |
| Secondary | Lets the app handle the volume keys and adjust only the secondary-screen volume without changing the primary volume. |
| Linked | Adjusts the primary media volume and maps the secondary screen to the same relative percentage. Optional automatic following also synchronizes changes made through Android or other apps. Choosing **Keep volume balance** as the linked adjustment in Settings makes both screens move together while preserving a difference set by hand instead of overwriting it. |
| Follow focus | Controls the most recently interacted-with display: the upper display uses primary volume and the lower display uses secondary volume. The target remains fixed while a volume key is held. |

All four modes support short presses and native-style press-and-hold adjustment. **Adjustment step** under **Settings → Key & controls** applies when the app handles the hardware volume keys: in Secondary and Linked modes, and when Follow focus targets the lower display. Primary mode and Follow focus on the upper display retain Android's native step size. When the hardware mode key is enabled, holding it cycles through the modes selected under **Settings → Key & controls → Modes in rotation** (at least two); otherwise, modes remain selectable from the app's main screen.

**Using the app while locked:** All modes work normally while the device is locked as long as the display remains on. After the display turns off, the volume keys can directly adjust only the primary volume; in Linked mode, the secondary volume follows those changes. Due to system limitations, holding a volume key may not adjust continuously, and Secondary or Follow focus cannot control the lower display in this state.

## Editions

| Edition | Package | Minimum Android | Secondary-volume backend | Recommended for |
| --- | --- | ---: | --- | --- |
| Lite | `io.github.duovolume.control.lite` | Android 5.0 / API 21 | `Settings.System` compatibility path | Retroid Pocket Duo (confirmed, installed through adb); AYN Thor (Android 13) |
| Standard | `io.github.duovolume.control` | Android 6.0 / API 23 | Shizuku or Root | Retroid Pocket Duo / Duo Lite users who cannot use adb; installs normally, not yet confirmed on the Duo |

Lite is the recommended edition on both the Retroid Pocket Duo and the stock AYN Thor firmware (Android 13). It only needs Android's modify-system-settings approval and does not depend on a companion app or service. Lite intentionally targets SDK 22: AOSP keeps a compatibility path that lets apps targeting Android 5.1 or lower modify custom `Settings.System` entries, while apps targeting newer SDK levels are rejected. `secondary_screen_volume_level` is such a vendor-defined entry on both devices.

See the relevant [AOSP SettingsProvider implementation](https://android.googlesource.com/platform/frameworks/base/+/master/packages/SettingsProvider/src/com/android/providers/settings/SettingsProvider.java) and Android's [`WRITE_SETTINGS` documentation](https://developer.android.com/reference/android/provider/Settings.System#canWrite(android.content.Context)).

Standard targets a modern Android SDK and uses additional authorization to provide the same secondary-volume controls. It is intended for users who value current Android security and compatibility behavior; it is not a more feature-complete edition. The editions can be installed together, but do not enable both accessibility key services at the same time.

### Uninstalling Lite

Android deletes a `Settings.System` entry when the app that last wrote it is uninstalled. After Lite has changed the lower-screen volume, uninstalling it therefore removes `secondary_screen_volume_level` from the device. Reinstalling Lite or Standard and changing the volume writes it again. To restore it by hand, run:

```bash
adb shell settings put system secondary_screen_volume_level 8
```

Updating Lite to a newer release does not trigger this; only a full uninstall does.

## Getting started

1. Install an edition: on the Retroid Pocket Duo, follow [Installing on a Retroid Pocket Duo](#installing-on-a-retroid-pocket-duo); on the AYN Thor, tap the Lite APK to install it.
2. Open Duo Volume Link and allow modify-system-settings access.
3. Enable the app's key service in Android Accessibility settings.
4. Open **Settings → Key & controls** and decide whether a hardware key should switch modes.
5. Select Primary, Secondary, Linked, or Follow focus on the main screen.

If you choose Standard, follow the authorization guidance on the main screen. Only the method selected by the user is active.

When hardware-key mode switching is disabled, the configured mode key keeps its original system behavior. Volume Up and Volume Down continue to follow the mode selected in the app.

## Privacy and permissions

The accessibility service filters hardware keys and uses only the display ID attached to UI events to calibrate Follow Focus. It does not retrieve window content or read screen text, touch input, or data from other apps.

- `MODIFY_AUDIO_SETTINGS` adjusts the primary media volume.
- `VIBRATE` provides mode-change feedback.
- `INTERNET` is used only when the user manually checks the latest GitHub Release.
- `WAKE_LOCK` briefly keeps the CPU active only while completing linked-volume synchronization with the screen off.
- Lite requests modify-system-settings access for its compatibility backend.
- Standard requests permission from the single backend selected by the user: either Shizuku for its UserService or `su` for Root access.

## How it works

AYN Thor firmware and Retroid Pocket Duo firmware both expose the secondary-screen volume through:

```text
Settings.System: secondary_screen_volume_level
Range: 0–15
```

Follow Focus observes the firmware’s `Settings.System: focus_change` value, which increments as focus changes between displays. After a reboot, the app invalidates the old odd/even mapping and calibrates it once from a reliable display source. Standard can use the current system focus state; the app window and accessibility display events provide fallback anchors. Once calibrated, only `focus_change` is used until the next reboot. Until an anchor is available, the app safely falls back to the primary display. The target is locked for the duration of each volume-key press.

Lite accesses this setting through Android's target-SDK compatibility behavior. Standard reads and writes it through either an official Shizuku UserService or a Root shell powered by [libsu](https://github.com/topjohnwu/libsu). It never uses both backends at once. Shared mode, preference, accessibility-service, and UI code lives in `app/src/main`; backend-specific code lives in `app/src/lite` and `app/src/standard`.

## Building

Requirements:

- Android Studio or Android SDK command-line tools
- Android SDK 35
- JDK 17 for Gradle

Clone the repository and build both editions:

```bash
git clone https://github.com/ctyldsley/DuoVolumeLink.git
cd DuoVolumeLink
./gradlew assembleLiteDebug assembleStandardDebug
```

On Windows PowerShell:

```powershell
.\gradlew.bat assembleLiteDebug assembleStandardDebug
```

Debug APKs are written to:

```text
app/build/outputs/apk/lite/debug/
app/build/outputs/apk/standard/debug/
```

Run static checks with:

```bash
./gradlew lintLiteDebug lintStandardDebug
```

## License

Duo Volume Link is available under the [MIT License](LICENSE).

The Standard edition uses Shizuku API under the MIT License and libsu under the Apache License 2.0. See [third-party notices](docs/THIRD_PARTY_NOTICES.md).
