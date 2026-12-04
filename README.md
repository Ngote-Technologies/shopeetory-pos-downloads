# ShopeeTory POS downloads

Public downloads for the ShopeeTory cashier desktop app. This repository
contains release documentation and installer binaries only. Application source
is maintained separately.

## Windows pilot

Accepted pilot installers appear
under [Releases](https://github.com/Ngote-Technologies/shopeetory-pos-downloads/releases)
after build, staging and physical-device checks are complete. Use Core
Settings → POS terminals for the accepted version and download checksum.

Pilot builds are **unsigned**, for Windows 10/11 x64, with assisted installation
and manual updates. Windows may display Unknown publisher or SmartScreen
warnings; some PCs can block unsigned applications. Contact ShopeeTory support
if blocked and keep Windows security protections enabled.

## Mac pilot

The assisted Mac pilot targets **macOS 13 Ventura or newer**, with separate
**Apple Silicon** and **Intel** DMGs. These use free ad-hoc signatures without
Apple Developer ID verification or notarization. Mac artifacts are available
only after recorded physical installation and upgrade acceptance on both CPU
families. Missing or disabled links in Core mean that installer is not ready.

In Apple menu → About This Mac, check Chip (M-series means Apple Silicon) or
Processor (Intel), then use the matching download in Core Settings → POS terminals.
Open the DMG, drag ShopeeTory POS to Applications, eject the DMG and launch from
Applications. macOS may block it: with support, verify source/checksum, attempt
to open the app, then use System Settings → Privacy & Security → Open Anyway if
offered. Keep Gatekeeper enabled and contact support if policy blocks it.

Mac assets use `ShopeeTory-POS_<version>_aarch64.dmg` or
`ShopeeTory-POS_<version>_x86_64.dmg`, each with separate
`release-macos-<architecture>.json`, `SHA256SUMS-macos-<architecture>.txt` and
`RELEASE_NOTES-macos-<architecture>.md`. Run `shasum -a 256 <file.dmg>` and compare
with the matching checksum file. Both architectures use the same reviewed
source/version. Mac versions are independent of the existing Windows link;
never replace the Windows 0.1.0 asset with changed binaries.

## Windows installation

1. Download the versioned MSI from a published pilot release. Internet is needed
   for initial setup and activation; WebView2 may need to be installed.
2. Ask the business manager to create an enrollment code under **Settings →
   POS terminals** in the ShopeeTory web app.
3. Enter the deployed HTTPS Core URL, terminal ID, one-time code and device name
   in POS. The manager assigns the cashier PIN in terminal settings.
4. Select the cashier name and sign in. Downloading the app does not activate
   a terminal or grant access to a business.

Every release includes an MSI, `SHA256SUMS.txt`, `release.json` and release
notes. Support can compare `Get-FileHash -Algorithm SHA256` on the downloaded
MSI against the checksum. This detects changed bytes; it does not provide a
verified publisher identity.

## Manual updates

Sync queued sales, end the shift and close POS. Install the newer MSI on Windows,
or replace the app in Applications on Mac. Keep
existing application data and credentials. Do not uninstall or reset the POS
cache to update. On Mac, keep Keychain entries too; an upgrade may request
Keychain access. If access is denied or the old cache cannot open, contact support
without deleting the key/data. Contact support before changing a device with
unsynced sales.

## Release operations

Only publish installers after compatible Core deployment and recorded staging,
physical installation, upgrade preservation and offline/reconnect acceptance.
Keep pending builds in unpublished draft prereleases. The release notes and
metadata must record the source revision, app and contracts versions, checksum,
signing/notarization status and acceptance evidence for each architecture.
Mac acceptance includes a browser download, macOS approval, Keychain approval
and denial recovery, A-to-B upgrades preserving encrypted cache/held orders,
non-default currencies, exact-once offline replay, and physical iPhone Safari
and Android Chrome pairing/scanning with the packaged app. Use a new version for changed binaries.

Never upload application source, `.env` files, logs containing customer data,
local terminal databases, credentials, signing keys or tokens. Paid signing,
hosting and build overage are outside this pilot. Public downloads do not waive
the product's pilot acceptance gates.
