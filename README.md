# dwallin

Map your home room by room, find your devices on the plan and understand its comfort. dwallin runs on your own devices. The home stays local and the nebul. account is optional.

## Install the preview

Take the file for your system from the [releases](https://github.com/moukrea/dwallin/releases). No account is needed. These are early previews and may still contain bugs.

| System | File ending | Before installing |
| --- | --- | --- |
| Windows 11, Intel or AMD | `windows-x86_64-unsigned.exe` | The installer has no commercial signature. If SmartScreen appears, choose **More info**, then **Run anyway**. Smart App Control may refuse it. No administrator rights are needed. |
| macOS 13.5 or later, Apple silicon | `macos-aarch64-adhoc.dmg` | Drag dwallin to Applications. Apple has not checked this version, so macOS blocks its first launch. Go to **System Settings → Privacy & Security** and choose **Open Anyway**. |
| Android 8 or later, 64-bit ARM | `android-aarch64.apk` | Android asks whether your browser may install apps, then asks you to confirm. Android System WebView must be up to date, version 110 or later. Android 8 and 9 have not been tested. |
| Ubuntu 24.04, Debian 13 or later | `linux-x86_64.deb` | `sudo apt install ./FILE.deb` |
| Fedora 43 or later | `linux-x86_64.rpm` | `sudo dnf install ./FILE.rpm` |
| Other Linux on Intel or AMD | `linux-x86_64.tar.gz` | Extract the whole folder and start `./dwallin` inside it. Needs glibc 2.39, GTK 3 and WebKitGTK 4.1. |

If a release has no file for your system, that version is not available for it. There is no version for iPhone and iPad yet. [SECURITY.md](SECURITY.md) explains how to verify a file.

## Start

Choose **Explore the show home** to visit a simulated flat, or **Create my home** to draw your own. dwallin follows the language of your device: English, French, German, Spanish, Italian or Portuguese, and English everywhere else. You can choose another one in **Settings → Language**.

Your home is stored on the device where you create it. This version cannot hand it over to another device or erase it from the app, so start with the show home or a test home on a phone. To see the home on another screen, invite that screen from **Account and devices**.

That device also runs the routines, and only while dwallin is open and unlocked on it. A phone may suspend dwallin as soon as it leaves the screen. For routines, create the home on a computer that stays on.

A command given in dwallin has priority over comfort and routines for two hours. A change made at the wall, on a valve or with a remote is not always recognised, so they may change it back. dwallin has only been tried on simulated devices so far. Do not rely on it for heating, locks or alarms: it skips a device that has been silent for six minutes, and it raises no alarm for a leak, smoke or gas.

On Linux, a USB Zigbee stick also needs an account that may use serial ports, often a member of the `dialout` group.

### What leaves the device

Your plan, your devices and your measurements stay on your own devices. On the internet, dwallin contacts:

- our website for a newer version, as described below, and GitHub when you download it
- Open-Meteo for the weather, once you give the position of your home. It receives that position rounded to about 5 km.
- Hugging Face for the furniture index and IKEA for 3D models and manuals, when you ask for them
- nebul. if you sign in to your account
- what you connect yourself, such as a bridge or a relay outside your home

On Android, a camera survey uses Google Play Services for AR, under Google's own terms.

### Remove dwallin

On a computer, removing dwallin leaves the home and the keys of your bridges in the folder `one.dwallin.client`, so that a new installation finds them. Delete it to erase them: it is in `%LOCALAPPDATA%` on Windows, where the uninstaller also offers it, in `~/Library/Application Support` on a Mac and in `~/.local/share` on Linux. Android deletes the home with the application.

## Updates

dwallin looks for a newer preview when it opens, when you come back to it after five minutes, and every six hours. The website then receives your IP address and the name of the application, as when you open a page. It receives nothing about your home. You can turn this off in **Settings → Updates**.

Make a backup first, in **Settings → Encrypted backup**, and keep the file and its passphrase on another device. It holds the plan, the furniture references, the preferences and the routines, not the keys of your bridges, your habits or the 3D files. There is no way back: once a later version has saved the home, an earlier one may not open it any more.

A new version is downloaded only when you ask for it. dwallin verifies the file, then your system takes over. Android asks you to confirm, and the first time to let dwallin install applications. On Windows, dwallin closes, installs the version and opens again. On a Mac, drag dwallin to Applications again. On Linux, use the software centre or the command that dwallin shows. With the archive, dwallin shows which folder to replace.

## Sources and licences

This is the distribution repository for [dwallin](https://dwallin.nebul.earth) by [nebul.](https://nebul.earth). The application source remains private during early access. Manually started checks here build a chosen revision in isolated runners. Their results are encrypted for the release owner. The release signing keys stay outside CI.

The application uses [AGPL-3.0-only](LICENSE). Each release carries `THIRD-PARTY-NOTICES.json`, also shown in **Settings → Licences**, and the source archives of its components under the MPL-2.0 and the GPL-3.0.

See [SECURITY.md](SECURITY.md) to report a problem.
