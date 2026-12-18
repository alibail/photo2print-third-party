# Source publication status

**Status: publication set up and published for the identified Photo2Print macOS camera runtime.**

The public repository contains the source archives identified for the runtime, a SHA-256 manifest, third-party notices, and recorded macOS build configuration notes.

## Published source archives

The following archives are committed under `source/archives/`:

- gphoto2 2.5.32
- libgphoto2 2.5.34 (includes the libgphoto2_port source)
- libexif 0.6.26
- libusb 1.0.30
- popt 1.19
- GNU libtool 2.6.2
- GNU gettext 1.0

Their SHA-256 values are recorded in `source/archives/SHA256SUMS`.

## Comparison with the macOS build directories

Freshly extracted gphoto2 2.5.32 and libgphoto2 2.5.34 source archives were compared against the corresponding working directories in `~/PhotoWorkflowBuild/downloads`.

The comparison reported no differences in the contents of existing source files. The reported differences were additional build/configuration outputs, sample photos and test programs in the working directories, and packaging/example files present only in the pristine source archives. No local source patch was identified by that comparison.

## Recorded build environment

The build logs identify the target as Apple Silicon macOS:

- Build/host: `aarch64-apple-darwin25.6.0`
- gphoto2 2.5.32: `gcc`
- libgphoto2 2.5.34: `gcc -std=gnu23`

The recorded compiler/linker settings are in `BUILD-CONFIGURATION.md`. Local home-directory paths have been replaced with generic placeholders.

## Maintenance note

This repository is the public source and notice location for the versions identified during this review. Keep it available while distributing the corresponding runtime, and update it when the bundled components, source versions, patches or build configuration change.

The comparison above is not a formal binary-to-source reproducibility audit or an independent legal compliance certification. The exact distribution format and applicable GPL/LGPL requirements should be considered when preparing a materially different runtime or release, particularly for dynamically linked libraries and macOS signing/replacement arrangements.

The existing target-Mac-built `camera-runtime` was not changed during this work and must not be replaced with a build from another machine.
