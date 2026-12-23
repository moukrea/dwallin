# Security and reporting

dwallin keeps the plan, the measurements and the credentials of your bridges on the device that hosts the home. Another screen only gets access after an explicit invitation, with the rights you choose. Revoking access cannot erase copies already received.

dwallin does not recognise networks yet. If the device that holds the home joins another one, a machine there that answers at the address of your Home Assistant can receive its access token. Until this is fixed, connect Home Assistant only on a device that stays at home.

## On the computer that hosts the home

The interface in a browser and the service for agents answer on the computer itself, `127.0.0.1`, and only with a key. The files of the page, the same for everyone, are the only thing sent without one. The key, the host and the origin are checked on the headers, before the rest of a request is read. A caller without a key is refused at once, its connection closes after ten silent seconds, and it gives way to every new one. Agents share half of the places at most, so none of them can keep the interface out, and you can always take a key back.

You create one key for each agent, choose what it may read and do, and can revoke it at any time. An agent never receives the location of the home. The sun, the weather and the simulations it reads are computed for an area about 5 km across, without altitude, time zone or place name. The plan keeps its shape and its orientation, and the names you wrote are passed on as they are. The app gives an agent the plan only if you leave that permission on.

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
