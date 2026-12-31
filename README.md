<p align="right">
  <img align="right" height="140" src="https://github.com/PureKFD/PureKFD/blob/v6/Icon.png?raw=true" alt="PureKFD Logo" style="float: right; border-radius: 10px;"/>
</p>

<h1 align="left">PureDKS — Mac.Core iOS Customization Project</h1>

<p align="left">
  <strong><a href="https://github.com/PureKFD/PureKFD/releases/latest">Download</a></strong>
  •
  <strong><a href="https://discord.gg/cCSwxqdvzx">Discord</a></strong>
  •
  <strong><a href="https://x.com/davidvelzqtpx4?s=11">Twitter</a></strong>
</p>

## Overview

PureDKS is a Mac.Core-maintained derivative of Lrdsnow's PureKFD v6 codebase. This repository begins by preserving the upstream project structure and interface while introducing its own identity, repository catalog configuration, and independently maintained changes. Compatibility and feature support must be verified per device and OS version; the upstream compatibility information is not a guarantee for PureDKS.

## Getting Started

1. **Compatibility:** Ensure your iOS device is running an iOS version 14.0 through 26.0.1/27.2.1.
3. **Installation:** Download PureKFD from the [github releases](https://github.com/PureKFD/PureKFD/releases/latest) for the latest release or [our discord](https://discord.gg/cCSwxqdvzx) for the latest betas.
4. **Customize:** Explore the vast array of tweaks, personalize your iOS experience, and make your device truly yours.

## Getting Started With SparseRestore

- please ensure to NOT sign PureKFD with a cert that is not specifically for PureKFD (for example, sideloading with a wildcard developer cert or enterprise cert)
1. in purekfd settings switch exploit to "SparseRestore"
2. get pairing file using a pc and [JitterbugPair](https://github.com/osy/Jitterbug/releases/tag/v1.3.1)
3. import pairing file into PureKFD using share sheet or file importer in settings
4. get [WireGuard](https://apps.apple.com/us/app/wireguard/id1441195209) and import the [SideStore WireGuard Config](https://github.com/sidestore/sidestore/releases/download/0.1.1/sidestore.conf)
5. go into purekfd and apply your tweaks!

## Building

1. Install the project prerequisites, including Theos where required by the upstream build.
2. Clone this repository recursively.
3. Open the project in Xcode.
4. Build the PureDKS target after its bundle and display settings have been configured.

## Credits

- [Lrdsnow](https://github.com/Lrdsnow): Original PureKFD developer and upstream codebase.
- Mac.Core: PureDKS fork maintenance and independent changes.
- Additional upstream credits and license terms are preserved in the repository.

### Disclaimer
This project is intended for educational purposes only. The code provided in this repository is designed to demonstrate concepts related to software exploitation and system vulnerabilities within a controlled, legal, and ethical environment. It should never be used for malicious purposes under any circumstances.
