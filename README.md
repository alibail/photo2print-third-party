# Photo2Print Third-Party Sources

This public repository provides source archives, licence information and build notes for the principal open-source components identified in the Photo2Print macOS camera runtime.

Photo2Print is a separate commercial application. The open-source components remain subject to their respective licences. Nothing in Photo2Print's commercial licence changes those third-party licence terms.

## Principal components

| Component | Version | Licence identified |
| --- | ---: | --- |
| [gphoto2](https://github.com/gphoto/gphoto2) | 2.5.32 | GNU GPL v2 |
| [libgphoto2](https://github.com/gphoto/libgphoto2) | 2.5.34 | GNU LGPL v2.1 |
| libgphoto2_port | 0.12.2 | GNU LGPL v2.1 |
| [libexif](https://github.com/libexif/libexif) | 0.6.26 | GNU LGPL v2.1 |
| [libusb](https://github.com/libusb/libusb) | 1.0.30 | GNU LGPL v2.1 |
| [popt](https://github.com/rpm-software-management/popt) | 1.19 | MIT |
| libltdl (GNU Libtool) | 2.6.2 | GNU LGPL v2.1, with GNU Libtool exception |
| libintl (GNU gettext runtime) | gettext 1.0 package | LGPL runtime component; see the source package materials |

## Repository contents

- Original source archives in `source/archives/`.
- SHA-256 checksums in `source/archives/SHA256SUMS`.
- Third-party notices in `THIRD-PARTY-NOTICES.txt`.
- Recorded macOS build settings in `BUILD-CONFIGURATION.md`.
- Source comparison and publication notes in `SOURCE-COMPLIANCE-STATUS.md`.

The gphoto2 2.5.32 and libgphoto2 2.5.34 source archives were compared against the corresponding working source directories used for the macOS build. No differences in the contents of existing source files were reported; the differences were generated build files, build artefacts, sample/test files and files present only in the pristine archives.

## macOS build note

The recorded build target was Apple Silicon macOS. The Photo2Print `camera-runtime` was built on the target Mac. It should not be replaced with binaries built on another machine.

## Scope

This repository covers third-party source and licence information. It does not contain the Photo2Print application source code. The recorded versions and build notes relate to the runtime examined when this repository was prepared; they should be reviewed and updated when bundled components or build configurations change.
