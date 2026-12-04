# Noble Relay: share one keyboard and mouse across computers

Noble Relay lets you control several computers with one keyboard and mouse. Move the pointer off the edge of a screen and it carries on at the next computer, with a shared clipboard and file sending. It works on your local network, everything is encrypted, and there is no account and no cloud.

**[Download the latest version](../../releases/latest)** for Windows (10 and 11, 64-bit) and macOS (Apple silicon and Intel). Linux is coming.

## What it does

- Share one keyboard and mouse: cross screen edges, jump with hotkeys, lock to one computer.
- Shared clipboard: text, images and files up to 500 MB, with a history of the last 20 copies.
- Send files and folders: nothing is saved until the other computer accepts; transfers resume after a dropped connection.
- Private by design: pair computers with a 6-digit code; traffic is encrypted (TLS 1.3) and no server is involved.
- Updates itself: Settings, then Updates.

## Install

### Windows

1. Download `Noble.Relay_<version>_x64-setup.exe` from the [latest release](../../releases/latest).
2. Run it. Windows may show a SmartScreen warning because the installer is not code-signed yet: choose **More info**, then **Run anyway**.
3. Install it on each computer, then pair them from the app.

### macOS

1. Download the right `.dmg` from the [latest release](../../releases/latest): `Noble.Relay_<version>_aarch64.dmg` for Apple silicon (M1 and later), or `Noble.Relay_<version>_x64.dmg` for Intel.
2. Open it and drag **Noble Relay** to **Applications**.
3. The app is not notarized yet, so macOS may block the first launch. Right-click the app, choose **Open**, then **Open** again.
4. Allow **Accessibility** and **Input Monitoring** when asked (System Settings, Privacy & Security). Noble Relay needs them to share your keyboard and mouse.
5. Install it on each computer, then pair them from the app.

Made by [Noble Wave](https://noble-wave.com). Released under the MIT license.
