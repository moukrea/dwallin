# Security and reporting

dwallin keeps the plan, the measurements and the credentials of your bridges on the device that hosts the home. Another screen only gets access after an explicit invitation, with the rights you choose. Revoking access cannot erase copies already received.

A connection that is not encrypted and holds a password, a token or a key, such as Home Assistant over HTTP or an MQTT broker with a password, is tied to the networks that you accepted for it, the first one being where you added it. An SMLIGHT coordinator always is. When the device that holds the home joins another network, that connection waits: dwallin sends no token, no password and no renewal until you come back or accept the new network. You can take a network back at any time. On the right network, it first compares what the device says about itself in public with what it said before. When a server offers HTTPS, dwallin keeps to its certificate.

**Bridges reached without encryption.** Anybody on the same network can read what travels over HTTP, or over MQTT without TLS. dwallin therefore keeps a password, a token or a key for the networks where you gave it, and checks who answers at the address before it sends it.

Home Assistant, deCONZ and openHAB receive it on the very connection on which they said what they are, at most two seconds after they last answered on it, unless they announce that they close it. The live socket of Home Assistant is a second connection: dwallin asks again who is there once it is open, then sends the token on it.

Some modules close each connection after one answer. The next one, which carries the password, has two seconds after that answer. A device that takes over the address within that time could receive the password. The radio line of an SMLIGHT coordinator opens after its page has said which one it is, and is not checked again. A device that takes over the address in between would receive the Zigbee traffic.

An MQTT broker receives the name and the password in the first message of a connection, and it has no identity to give. Just before each connection, dwallin checks that a broker answers at the address. The connection then has five seconds to be accepted. Another broker at that address, or a device that takes it over within that time, could receive the password.

A WLED checks no password, so dwallin sends it none. A Shelly from the second generation on never receives its password, only a digest of it and of the order. dwallin notes the generation of a module, and gives neither of them to one that later says it is older. The digest does not prove that the module is the right one. A device that takes over its address can show a false state, say that the order is done, pass that same order on, play it again later, and try guesses of the password on what it received. Choose a long password.

Two limits remain. Two networks that use the same addresses look the same to dwallin: only the identity of the device tells them apart. An MQTT broker has none to give, a Tasmota with a password only says that it is a Tasmota, and an SMLIGHT coordinator with a password says which one it is through its announcement, since its firmware 2.3. openHAB gives none either, and Home Assistant only says which one it is by its announcement on the network. Without that identity, the password goes to whatever asks for one at that address. And an unencrypted connection can be read by the other devices of your own network.

**Up to 0.1.7.** A device that took over the address of a recent Shelly could receive its password, by giving the number of the module, which it tells everybody, and saying that it was an older model. Before 0.1.7, the number alone was enough. If you think that this happened, update dwallin first. Then change the password on the module, and give the new one with **Replace key** on its connection in dwallin. Its name, its room, its permissions and the routines that use it stay as they are.

## On the computer that hosts the home

The interface in a browser and the service for agents answer on the computer itself, `127.0.0.1`, and only with a key. The files of the page, the same for everyone, are the only thing sent without one. The key, the host and the origin are checked on the headers, before the rest of a request is read. A caller without a key is refused at once, its connection closes after ten silent seconds, and it gives way to every new one. Agents share half of the places at most, so none of them can keep the interface out, and you can always take a key back.

You create one key for each agent, choose what it may read and do, and can revoke it at any time. An agent never receives the location of the home. The sun, the weather and the simulations it reads are computed for an area about 5 km across, without altitude, time zone or place name. The plan keeps its shape and its orientation, and the names you wrote are passed on as they are. The app gives an agent the plan only if you leave that permission on.

## On a phone

Without a passphrase, the key of the home lies beside its file, so that the home opens by itself. On a phone, that key is closed by the Keystore of Android or the Keychain of iOS and only opens there: a copy of the files is not enough. dwallin asks Android and iOS to leave the home out of their backups. A phone that can change the home and has a screen lock also asks for your face, your fingerprint or its code after five minutes away. You choose another delay or turn it off in the settings. This question protects the screen of dwallin, not its files.

During a scan, an Android phone keeps some pictures of the camera, so that you can mark a ruler on them. Each scan has its own key, closed by the Keystore of Android. The pictures never leave the phone and enter no backup, neither the one of dwallin nor the one of Android. dwallin erases them when you delete the scan, or one hour after you keep its plan. If it is not on the screen at that moment, it does so as soon as you open it again. If you have several homes, it does so when the home of that scan is open.

## The nebul. account

The account is optional, and the home works in full without it. dwallin calls `nebul.earth` for it only from the screens of the account, once you ask for a code or are signed in: to sign in and out, to read the account once a day when you open its page, to list its devices, to remove one or to rename this one. The service receives your email address, the name and the system of this device, the version of dwallin and your network address. It never receives the plan, the measurements, the invitations or the credentials of your bridges.

While you wait for a code by email with that screen in front of you, dwallin also asks the service, ten seconds after the email has left, whether its emails go out on time. That question is the same for everyone. It holds neither your address nor anything about you or your home.

## Verify a download

Download previews only from the [releases](https://github.com/moukrea/dwallin/releases) of this repository. The [website](https://dwallin.nebul.earth) never leads to other files.

Every release has a signed list of its files. Take `SHA256SUMS` and `SHA256SUMS.sig` from the release, and the public key [dwallin-update.pub](dwallin-update.pub) from this repository. With OpenSSL 3, in the folder of your download:

~~~sh
openssl pkeyutl -verify -pubin -inkey dwallin-update.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum --ignore-missing --check SHA256SUMS
~~~

The first command must answer `Signature Verified Successfully`, the second must say `OK` beside the file you downloaded. On a Mac, use `shasum -a 256` and compare the value yourself. On Windows, use `Get-FileHash` in PowerShell.

The key is Ed25519. The SHA-256 of its file is `0c8f1869d3088976aa6eaa84e6df6ec1412d6eb6af8f9ae91feae10d4af7c9f4`. Installed applications hold the same key and refuse any announcement that it did not sign.

### Android

The APK carries its own signature. Android installs an update only when its certificate is the one of the installed copy. The SHA-256 fingerprint of the dwallin certificate is:

~~~text
61:A9:82:EA:1F:2E:18:32:12:A7:A0:62:D2:5B:24:4B:C3:64:B8:53:6E:8F:0C:AA:B0:96:E4:45:0F:01:8A:7C
~~~

`apksigner verify --print-certs FILE.apk` from the Android SDK shows it.

### Windows and macOS

These previews have no publisher certificate. The Windows installer is unsigned, and the Mac application has a local signature that Apple has not checked. The warnings of your system are expected. The signed list above is what ties the file to this project.

## Updates

The application reads `config.json` and `config.sig` from [dwallin.nebul.earth](https://dwallin.nebul.earth/ch/canary/config.json). It checks the signature before reading the document, then the product, the channel and a strictly newer version. A package comes from the releases of this repository, only at your request, and must have the exact size and SHA-256 of the signed document. A server can delay an announcement, but it cannot make the application accept another file.

## Dependencies

Every Rust and npm package that dwallin is built from is compared each day, and before each release, with the public advisories of RustSec and npm. A package with a known flaw is updated. When that is not possible yet, the reason is written down with a last day, and the check fails again after it.

## Report a problem

For a security weakness, use [private vulnerability reporting](https://github.com/moukrea/dwallin/security/advisories/new) on this repository, with a minimal description, the platform and the version. For anything else that does not work, write to [support@nebul.earth](mailto:support@nebul.earth).

In both cases, never include a pairing link, a session address, a bridge token, a passphrase or a plan of a real home.
