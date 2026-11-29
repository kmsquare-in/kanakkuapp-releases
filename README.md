# KanakkuApp downloads

Installers for KanakkuApp, a GST billing app. This repository holds releases only, not the source code.

Get them from [Releases](https://github.com/kmsquare-in/kanakkuapp-releases/releases).

| System | File |
|---|---|
| Windows 11, 64-bit | `KanakkuApp-Setup-<version>.exe` |
| Ubuntu 24.04, 64-bit | `kanakkuapp_<version>_amd64.deb` |

Versions with `-rc` are release candidates for testing. Do not use them with real data.

## Install

- **Windows:** run the file. It is not signed, so Windows warns you: choose **More info**, then **Run anyway**. Where Smart App Control is on, it cannot be installed.
- **Ubuntu:** `sudo apt install ./kanakkuapp_<version>_amd64.deb`

## Check a download

Compare the file's SHA-256 with its line in `SHA256SUMS`.

- Windows: `Get-FileHash <file>`
- Ubuntu: `sha256sum --check --ignore-missing SHA256SUMS`

The "Source code" links on a release hold only this page.
