# Source compliance status

**Status: in preparation — not yet complete for a binary release.**

This repository has been created to hold corresponding source and licence materials for the third-party components distributed with Photo2Print.

Before relying on this repository as the source-code offer for a release, the maintainer must:

1. Add the exact gphoto2 2.5.32 and libgphoto2 2.5.34 source trees used for the build, including any local modifications.
2. Add the libgphoto2_port 0.12.2 source (part of the libgphoto2 source distribution) and any patches.
3. Record exact source provenance for bundled libexif, libusb, popt, libltdl and libintl libraries, and provide the corresponding source/patches as required by their licences.
4. Include build scripts, configuration options and other materials required by the relevant licences.
5. Compare the source and build records against the exact binaries shipped in the application.
6. Verify the applicable GPL/LGPL notices, source-offer wording and LGPL relinking/replacement arrangements for each macOS distribution format.

Do not describe this repository as containing all corresponding source until these steps have been completed. A link to a repository is only useful if it contains the exact corresponding source required for the distributed binaries and remains accessible for the required period.

The current macOS runtime is target-built. Do not replace or rebuild the user's existing `camera-runtime` as part of this documentation work.
