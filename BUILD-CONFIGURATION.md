# macOS build configuration notes

These notes record settings visible in the `config.log` files for the existing Apple Silicon build. They are not a substitute for the full original configure commands or a tested reproducible build script.

## Build target

- Architecture/build: `aarch64-apple-darwin25.6.0`
- Host: `aarch64-apple-darwin25.6.0`

## gphoto2 2.5.32

Recorded settings:

```text
CC=gcc
CFLAGS=-g -O2 -Wall -Wmissing-declarations -Wmissing-prototypes -Werror=incompatible-pointer-types -Werror=implicit -Werror=int-conversion -g
LDFLAGS=-L$BUILD_ROOT/runtime/lib -Wl,-rpath,$BUILD_ROOT/runtime/lib -Wl,-rpath,$BUILD_ROOT/runtime/lib/external -Wl,-headerpad_max_install_names -g
LIBS=-lm
PACKAGE_VERSION=2.5.32
```

The original configuration used the local runtime library and external-library directories under the build workspace. `$BUILD_ROOT` is a placeholder for that workspace; the maintainer's personal absolute path is intentionally not published.

## libgphoto2 2.5.34

Recorded settings:

```text
CC=gcc -std=gnu23
CFLAGS=-g -O2 -Werror=unknown-warning-option -Wall -Wextra -Wmost -Werror=incompatible-pointer-types -Werror=implicit -Werror=int-conversion -Wno-error=reserved-identifier -Wno-error=documentation-deprecated-sync -Wno-unused-parameter
LDFLAGS=
LIBS=-lm -L/opt/homebrew/lib -lltdl
PACKAGE_VERSION=2.5.34
```

## Limitations

- These values were read from the generated `config.log` files; the complete configure invocation and exact build/install command sequence have not yet been captured here.
- This document does not claim that another developer can reproduce the exact distributed binaries from these notes alone.
- Do not copy or substitute another machine's `camera-runtime`. The existing runtime was built on the target Mac and must remain untouched unless deliberately rebuilt there.
