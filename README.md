# FUTO Keyboard + Emoji Bar (unofficial fork)

A modified version of [FUTO Keyboard](https://github.com/futo-org/android-keyboard), the offline, privacy-focused Android keyboard. This fork adds a row with your most recently used emojis, always one tap away above the keyboard.

<p align="center">
  <img src="docs/emoji-bar.png" width="420" alt="Keyboard with a row of recently used emojis above the suggestion bar">
</p>

> **This is a modified, unofficial version.** It is not made, endorsed or supported by FUTO. For the original app, go to [keyboard.futo.tech](https://keyboard.futo.tech/).

## What's different

### Recent emoji bar

- Shows your recently used emojis in a scrollable row above the suggestion bar.
- Emojis don't move while you tap them. The order updates the next time the keyboard opens.
- A button at the end of the row opens the full emoji picker.
- Hidden in password, number, phone and date fields.
- On by default. You can turn it off with **Show emoji bar** in **Typing preferences**.

### Import from the official app

The fork installs next to the official FUTO Keyboard instead of replacing it, so your settings don't carry over automatically. To bring them across:

1. In the official app, open **Settings → Miscellaneous → Export configuration** and save the `.backup` file.
2. In this fork, open **Settings → Miscellaneous → Import from FUTO Keyboard** and select that file. If the official app is installed, the first-time setup offers this too.

This imports settings, themes, personal dictionary, learned words and recent emojis. The official app is not touched, but **the settings you already have in this fork are replaced**.

Everything else works as in FUTO Keyboard.

## Install

1. Download the APK from the [Releases page](https://github.com/MoscaLosca/android-keyboard/releases). Pick the most recent version.
2. Open it on your phone and allow installation from your browser or file manager if Android asks.
3. Open the app, which appears as **FUTO Keyboard [Dev Build]**, and follow the setup.

Requires Android 7.0 or later. The current releases are test builds (pre-releases), so expect some rough edges.

To update, download the new APK from the same page. The update check inherited from FUTO Keyboard points to the official app, not to this fork.

## Build from source

Clone with submodules:

```bash
git clone --recursive https://github.com/MoscaLosca/android-keyboard.git
cd android-keyboard
```

If you already cloned without `--recursive`:

```bash
git submodule update --init --recursive
```

Open the project in Android Studio, or set `sdk.dir=/path/to/android-sdk` in a `local.properties` file and run:

```bash
./gradlew assembleUnstableDebug
```

## Bugs and contributions

Please don't report problems with this fork to FUTO. If a bug also happens in the official app, report it [upstream](https://github.com/futo-org/android-keyboard/issues). If it only happens here, open an issue or pull request in this repository.

To help with translations or keyboard layouts, contribute to the original project: [translations](https://i18n-keyboard.futo.org/), [layouts](https://github.com/futo-org/futo-keyboard-layouts).

## License and credits

FUTO Keyboard is developed by FUTO and based on [LatinIME](https://android.googlesource.com/platform/packages/inputmethods/LatinIME), the Android Open Source Project keyboard.

The code, including the changes in this fork, is distributed under the [FUTO Source First License 1.1](LICENSE.md), which allows modification and redistribution only for non-commercial purposes and free of charge. See [NOTICE](NOTICE) for the original AOSP code.
