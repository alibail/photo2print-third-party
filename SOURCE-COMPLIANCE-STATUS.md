# Source compliance status

**Status: source archives published; final release compliance checks remain.**

## Published source archives

The following upstream source archives are committed under `source/archives/`:

- gphoto2 2.5.32
- libgphoto2 2.5.34 (includes the libgphoto2_port source)
- libexif 0.6.26
- libusb 1.0.30
- popt 1.19
- GNU libtool 2.6.2
- GNU gettext 1.0

Their SHA-256 values are recorded in `source/archives/SHA256SUMS`.

## Comparison with the macOS build directories

The maintainer compared freshly extracted gphoto2 2.5.32 and libgphoto2 2.5.34 source archives against the corresponding working directories in `~/PhotoWorkflowBuild/downloads`.

The comparison reported no lines indicating that an existing file's contents differed. The reported differences were additional files in the working build directories (generated build/configuration files, build outputs, sample photos and test programs) and some packaging/example files present only in the pristine source archives. No local source patch was identified by this comparison.

This is a useful check, but it is not a complete binary-to-source reproducibility audit. The original source archives are retained unchanged in this repository.

## Known macOS build environment

The build logs identify the target as Apple Silicon macOS:

- Build/host: `aarch64-apple-darwin25.6.0`
- gphoto2: version 2.5.32, built with `gcc`
- libgphoto2: version 2.5.34, built with `gcc -std=gnu23`

The recorded compiler/linker settings are summarised in `BUILD-CONFIGURATION.md`. Paths have been made relative/generic rather than publishing the maintainer's local home-directory path.

## Remaining before relying on this repository for a commercial binary release

1. Preserve the exact configure/build/install commands and any build scripts used for the distributed binaries. The configuration log values are documented, but this repository does not yet claim to contain a fully reproducible build recipe.
2. Confirm whether any changes were made outside the two compared source directories, including patches or configuration changes applied during the build.
3. Confirm the exact source provenance and licence notice for every bundled supporting library, particularly the actual libintl runtime library.
4. Review the applicable GPL/LGPL source-distribution, notice, and LGPL library replacement/relinking requirements for the macOS application packaging and signing arrangement.

Do not describe this repository as a completed corresponding-source release until those points have been checked. The relevant obligations depend on the exact binaries and how they are distributed.

The existing target-Mac-built `camera-runtime` must not be replaced or rebuilt as part of this documentation work.
