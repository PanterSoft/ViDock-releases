# ViDock downloads

ViDock lends the monitors, mouse and keyboard of one computer to another, over a Thunderbolt or network cable. It runs on Windows and macOS.

This repository only holds the downloads. The source code is not public.

## Install

Get the newest version from [Releases](https://github.com/PanterSoft/ViDock-releases/releases/latest):

| File | For |
|---|---|
| `vidock-<version>-windows-x64-setup.exe` | Windows (x64), no administrator needed |
| `vidock-<version>-macos-arm64.dmg` | Mac with Apple chip |
| `vidock-<version>-macos-x64.dmg` | Mac with Intel chip |

Install the same version on both computers. The `.tar.gz` files are for the built-in updater.

## Check a download

Every release carries `SHA256SUMS.txt`, signed with the key in [`update-key.pem`](update-key.pem) (Ed25519). ViDock checks both before it installs an update. By hand, with OpenSSL 3:

```sh
xxd -r -p SHA256SUMS.txt.sig > sig
openssl pkeyutl -verify -pubin -inkey update-key.pem -rawin -in SHA256SUMS.txt -sigfile sig
sha256sum --check --ignore-missing SHA256SUMS.txt
```
