# ShopeeTory POS downloads

Public downloads for the ShopeeTory cashier desktop app. This repository
contains release documentation and installer binaries only. Application source
is maintained separately.

## Windows pilot

The first Windows installer is being prepared. A public download will appear
under [Releases](https://github.com/Ngote-Technologies/shopeetory-pos-downloads/releases)
after build, staging and physical-device checks are complete. An empty Releases
page means that no installer is available yet.

Pilot builds are **unsigned**, for Windows 10/11 x64, with assisted installation
and manual updates. Windows may display Unknown publisher or SmartScreen
warnings; some PCs can block unsigned applications. Contact ShopeeTory support
if blocked and keep Windows security protections enabled. macOS downloads are
not part of this initial pilot.

## Installation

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

Sync queued sales, end the shift, close POS, and install the newer MSI. Keep
existing application data and credentials. Do not uninstall or reset the POS
cache to update. Contact support before changing a device with unsynced sales.

## Release operations

Only publish installers after compatible Core deployment and recorded staging,
physical installation, upgrade preservation and offline/reconnect acceptance.
Keep pending builds in unpublished draft prereleases. The release notes and
metadata must record the source revision, app and contracts versions, checksum,
unsigned status and acceptance evidence. Use a new version for changed binaries.

Never upload application source, `.env` files, logs containing customer data,
local terminal databases, credentials, signing keys or tokens. Paid signing,
hosting and build overage are outside this pilot. Public downloads do not waive
the product's pilot acceptance gates.
