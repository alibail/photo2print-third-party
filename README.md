# Photo2Print Third-Party Sources

This repository is intended to hold the corresponding source code and licence materials for open-source components distributed with Photo2Print.

Photo2Print is a separate commercial application. The open-source components listed here remain subject to their respective licences. Nothing in Photo2Print's commercial licence changes those third-party licence terms.

## Components currently identified in the macOS camera runtime

The versions below were identified from the Photo2Print macOS runtime and its build records. They are an inventory, not yet a complete source-code compliance bundle.

| Component | Version | Licence identified |
| --- | ---: | --- |
| [gphoto2](https://github.com/gphoto/gphoto2) | 2.5.32 | GNU GPL v2 |
| [libgphoto2](https://github.com/gphoto/libgphoto2) | 2.5.34 | GNU LGPL v2.1 |
| libgphoto2_port | 0.12.2 | GNU LGPL v2.1 |
| [libexif](https://github.com/libexif/libexif) | 0.6.26 | GNU LGPL v2.1 (source distribution's COPYING text) |
| [libusb](https://github.com/libusb/libusb) | 1.0.30 | GNU LGPL v2.1 |
| [popt](https://github.com/rpm-software-management/popt) | 1.19 | MIT |
| libltdl (GNU Libtool) | 2.6.2 | GNU LGPL v2.1, with GNU Libtool exception |
| libintl (GNU gettext runtime) | 1.0 Homebrew package | Runtime library licence to be confirmed against exact source used |

## Source and build status

The source trees and build records for gphoto2 2.5.32 and libgphoto2 2.5.34 were present in the maintainer's macOS build workspace when this repository was started.

**The exact source trees, any local patches, and reproducible build instructions have not yet been committed.** Until those materials are added and checked against the distributed binaries, this repository should not be treated as the completed corresponding-source offer for a Photo2Print release.

The build was performed on Apple Silicon macOS. The runtime's `camera-runtime` directory is a target-Mac-built runtime; it must not be replaced with binaries built on another machine.

## Repository contents (planned)

- Exact corresponding source releases for the components listed above.
- Any local patches applied to those releases.
- Build scripts, configuration options, and dependency/version information needed to reproduce the bundled components.
- Original upstream licence and copyright notices.

## Maintainer contact

For questions about the third-party components distributed with Photo2Print, contact:

**support@photo2print.co.uk**

## Important

This repository is source and licence information for third-party components. It is not the source code for the Photo2Print application itself.
