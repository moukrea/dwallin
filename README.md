# dwallin

Map your home room by room, find your devices on the plan and understand its comfort. dwallin runs on your own devices. The home stays local and the nebul. account is optional.

## Install the preview

Take the file for your system from the [releases](https://github.com/moukrea/dwallin/releases). No account is needed. These are early previews and may still contain bugs.

| System | File ending | Before installing |
| --- | --- | --- |
| Windows 11, Intel or AMD | `windows-x86_64-unsigned.exe` | The installer has no commercial signature. If SmartScreen appears, choose **More info**, then **Run anyway**. Smart App Control may refuse it. No administrator rights are needed. |
| macOS 13.5 or later, Apple silicon | `macos-aarch64-adhoc.dmg` | Drag dwallin to Applications. Apple has not checked this version, so macOS blocks its first launch. Go to **System Settings → Privacy & Security** and choose **Open Anyway**. |
| Android 8 or later, 64-bit ARM | `android-aarch64.apk` | Android asks whether your browser may install apps, then asks you to confirm. Android System WebView must be up to date, version 110 or later. dwallin is tried on simulated Android 10, 14 and 17. Android 8 and 9 have not been tested. |
| Ubuntu 24.04, Debian 13 or later | `linux-x86_64.deb` | `sudo apt install ./FILE.deb` |
| Fedora 43 or later | `linux-x86_64.rpm` | `sudo dnf install ./FILE.rpm` |
| Other Linux on Intel or AMD | `linux-x86_64.tar.gz` | Extract the whole folder and start `./dwallin` inside it. Needs glibc 2.39, GTK 3 and WebKitGTK 4.1. |

On a Mac with macOS 15 or later, the first time dwallin speaks to a device, macOS asks whether to allow dwallin to find devices on local networks: choose **Allow**. As long as nobody has answered, or after **Don't Allow**, no order, not even one from a routine, reaches the devices on your network. That Mac says so above every page; a linked screen only says that the device is not responding. If you do not see the question, or if you have refused, turn on dwallin in **System Settings → Privacy & Security → Local Network**. After a refusal, macOS does not ask again, not even after an update of dwallin.

If a release has no file for your system, that version is not available for it. There is no version for iPhone and iPad yet. [SECURITY.md](SECURITY.md) explains how to verify a file.

## Start

Choose **Explore the show home** to visit a simulated flat, or **Create my home** to draw your own. dwallin follows the language of your device: English, French, German, Spanish, Italian or Portuguese, and English everywhere else. You can choose another one in **Settings → Language**.

### Scan the home

On an Android phone with ARCore and its measure of depth, choose **Scan the home**, walk from room to room and film. The plan draws itself, and there is nothing to mark. Choose **Finish**, then **Keep**. The [list of Google](https://developers.google.com/ar/devices) names these phones, with “Supports Depth API”. Anywhere else, dwallin offers to draw the rooms, to trace them on a picture or to import a file.

For the real size, put a ruler or anything straight of a known length on the floor and film it closely, from two or three sides. Choose **Ruler**, tap its two ends and type its length. You can do it at any moment until you keep the scan.

A wall that the scan did not see well is dashed: tap it to type its length. Surfaces are approximate, to about ten per cent. A dark room or bare walls stay dashed, and after the phone has lost its position several times a room can be in a wrong place. The scan of this version has never been tried in a real home, only on simulated phones and with test films. Check a length or two with a tape measure.

### Your home and your screens

The first home of a device opens once on a page about the nebul. account. The account is optional: choose **Continue without an account** and all of dwallin works.

Your home is stored on the device where you create it. To see it on another screen, invite that screen from **Settings → Linked screens**. **Settings → Delete this home from this device** erases the home with its copies and its keys.

To move it to another computer, choose **Settings → Transfer this controller**. dwallin stops the home there and writes it in one file closed by a passphrase, with its connections, its linked screens and its Zigbee and Matter networks. Plug the Zigbee adapter into the other computer, choose **Open a backup** there. If it already has a home, choose **Settings → Open a transferred home**. Erase the file once the home works there, and never let the home run on both.

An encrypted backup, in **Settings → Encrypted backup**, is for the day when that device is lost. It opens in the same place, and on Android you can also share the file with dwallin from another application. It does not carry the access to your devices: connect them again, start your routines and link your screens again.

That device also runs the routines, while dwallin runs on it and the home is unlocked. **Settings → Home running** says what it does there:

- On a computer, dwallin goes on when you close its window, as soon as the home has a routine, a connection or a linked screen. Its icon, near the clock or in the menu bar, brings the window back, and so does starting dwallin again. The home stays unlocked meanwhile: on a shared computer, choose **Settings → Lock home**, which also stops the routines and the linked screens. dwallin can open when the computer starts. A computer that sleeps runs nothing.
- On Android, **Keep the home running** lets dwallin work with the screen off, behind a permanent notification. Leave that phone at home on its charger. Some brands stop applications anyway.

A home with a passphrase waits for it after each restart.

A command given in dwallin has priority over comfort, routines and night heating for two hours. For night heating, “I’m leaving”, **Away** and **Night** end that at once. A change made at the wall, on a valve or with a remote is not always recognised, so they may change it back. We have only tested devices in simulation so far. Do not rely on dwallin for heating, locks or alarms. A shutter, a heater or a window contact that says nothing is believed as long as its bridge says that it is online. An alarm for water, smoke, gas or carbon monoxide shows on every screen where dwallin is open. It also arrives as a notification on the computer that holds the home, even with its window closed, and on an Android phone that keeps the home running. A linked Android phone receives it once you turn that on in **Settings → Notifications**. Nothing arrives when the device that holds the home is off or asleep, and a notification does not replace the siren of a detector.

On Linux, the `.deb` and `.rpm` packages let whoever uses the computer open a USB Zigbee stick. With the archive, run `sudo cp 70-dwallin.rules /etc/udev/rules.d/` once, then plug the stick in again. A controller that runs as a service needs an account that may use serial ports, often a member of the `dialout` group.

### What leaves the device

Your plan, your devices and your measurements stay on your own devices. On the internet, dwallin contacts:

- our website for a newer version, as described below, and GitHub when you download it
- Open-Meteo for the weather, once you give the position of your home. It receives that position rounded to about 5 km.
- Hugging Face for the furniture index and IKEA for 3D models and manuals, when you ask for them
- nebul. if you sign in to your account
- what you connect yourself, such as a bridge or a relay outside your home

On Android, a scan uses Google Play Services for AR, under Google's own terms. To know whether a phone can scan, Google may receive its model, and nothing about your home. The pictures of the camera stay on the phone, as [SECURITY.md](SECURITY.md) says.

### Remove dwallin

On a computer, removing dwallin leaves the home and the keys of your bridges in the folder `one.dwallin.client`, so that a new installation finds them. To erase them, choose **Settings → Delete this home from this device** before you remove dwallin, or delete that folder after: it is in `%LOCALAPPDATA%` on Windows, where the uninstaller also offers it, in `~/Library/Application Support` on a Mac and in `~/.local/share` on Linux. Android deletes the home with the application.

## Updates

dwallin looks for a newer preview when it opens, when you come back to it after five minutes, and every six hours. The website then receives your IP address and the name of the application, as when you open a page. It receives nothing about your home. You can turn this off in **Settings → Updates**.

Make a backup first, in **Settings → Encrypted backup**, and keep the file and its passphrase on another device. It holds the plan, the furniture references, the preferences, the routines and the addresses of your bridges, not their keys, your habits or the 3D files.

Before a new version changes the file of your home, it keeps the former one in **Settings → Previous versions**, on the same device. Do not install an earlier version over a later one: it does not open a home saved by the later one. It changes nothing, and the home opens again once the later version is back. Android refuses an earlier version over a later one, and removing dwallin there deletes the home.

A new version is downloaded only when you ask for it. dwallin verifies the file, then your system takes over. Android asks you to confirm, and the first time to let dwallin install applications. At the end, press **Open** in the window of Android. On Windows, dwallin closes, installs the version and opens again. On a Mac, dwallin opens a window with the new version: close dwallin, drag it from that window to Applications, choose **Replace** when Finder asks, then open dwallin again. macOS did not block it when we tried this. If you download the new version with a browser instead, macOS can block it as it did the first time: allow it in the same way. On Linux, use the software centre or the command that dwallin shows. With the archive, dwallin shows which folder to replace.

## Get help

Write to [support@nebul.earth](mailto:support@nebul.earth). In dwallin, **Settings → Report a problem** prepares a short text with the version, your system and the last error codes. It says nothing about your home. Read it, add what happened and send it yourself.

Never send a plan of your home, a pairing link, a session address, a bridge token or a passphrase. A security weakness has its own [private report](SECURITY.md).

## Sources and licences

This is the distribution repository for [dwallin](https://dwallin.nebul.earth) by [nebul.](https://nebul.earth). The application source remains private during early access. Manually started checks here build a chosen revision in isolated runners, and a daily one compares the dependencies with the public advisories. Their results are encrypted for the release owner. The release signing keys stay outside CI.

The application uses [AGPL-3.0-only](LICENSE). The source code will be published when early access ends. Each release carries `THIRD-PARTY-NOTICES.json`, also shown in **Settings → Licences**, and the source archives of its components under the MPL-2.0, the GPL-3.0 and the CPL-1.0.
