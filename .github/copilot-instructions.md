# Dislocker – Copilot Instructions

## What this project is

Dislocker reads and writes BitLocker-encrypted partitions on Linux, macOS, and FreeBSD. It is a **C library** (`libdislocker`) plus several binaries that wrap it.

## Build

Run cmake from the **project root** (never from `src/`):

```bash
cmake .
make
sudo make install      # optional
make uninstall         # to remove
```

Build a single binary:
```bash
cmake .
make dislocker-fuse    # or dislocker-file, dislocker-metadata, dislocker-bek
```

Custom compiler flags:
```bash
# Relax -Werror (useful when compiler versions produce new warnings)
cmake -D WARN_FLAGS:STRING="-Wall -Wextra" .

# Disable FUSE support
cmake -DWITH_FUSE=OFF .

# Disable Ruby bindings
cmake -DWITH_RUBY=OFF .
```

Dependencies: `gcc`/`clang`, `cmake ≥ 3.5`, `make`, `pkg-config`, FUSE 3 headers (`libfuse3-dev`), mbedTLS 3 headers (`libmbedtls-dev`). Ruby headers are optional (enable `dislocker-find`).

macOS: install [Homebrew](https://brew.sh) then `brew install cmake pkgconf mbedtls` and mount via macFUSE.

## Test

The only automated test target is the one used in CI:
```bash
make travis-test       # runs each binary with -h and checks man page install
```

There are no unit tests. CI is Travis CI (`.travis.yml`): builds with both `gcc` and `clang` on Linux (focal/bionic/xenial) and macOS.

## Architecture

```
libdislocker  (shared library, built from src/ sources)
├── accesses/       key derivation: BEK file, recovery password, user password
├── metadata/       BitLocker volume metadata parsing (datums, VMK, FVEK, GUID, …)
├── encryption/     AES-CBC, AES-XTS, Elephant diffuser, CRC32
├── inouts/         sector-level I/O and read/write preparation
├── ntfs/           NTFS clock and encoding helpers
├── xstd/           thin wrappers around stdio/stdlib used throughout
└── logs/           Windows FVE event descriptor definitions

Binaries (each is a thin main + link to libdislocker):
  dislocker-fuse      FUSE mount – exposes a virtual NTFS file (dislocker-file)
  dislocker-file      full flat decrypt to a regular file
  dislocker-metadata  print volume metadata info
  dislocker-bek       dissect a .bek (BitLocker External Key) file
  dislocker-find      Ruby script to locate BitLocker partitions (optional)
```

The public API lives in `include/dislocker/`. Internal-only types and functions use `*.priv.h` headers that are not installed.

## Key conventions

### Public API lifecycle
All callers follow: `dis_new()` → `dis_configure()` → `dis_initialize()` → `dislock()`/`enlock()` → `dis_destroy()`. The opaque handle `dis_context_t` (a pointer to `struct _dis_ctx`) is threaded through every API call.

### Error handling
- Return `DIS_RET_SUCCESS` (0) on success; negative `DIS_RET_ERROR_*` constants on failure (defined in `include/dislocker/return_values.h`).
- The global `dis_errno` carries the low-level `errno` value when a high-level error is returned. Always set `dis_errno` alongside non-zero returns.

### Configuration options
Options are passed to the library via the `dis_opt_e` enum (`include/dislocker/config.h`). The split between command-line options (`DIS_OPT_VOLUME_PATH` … `DIS_OPT_DONT_CHECK_VOLUME_STATE`) and programmatic options (`DIS_OPT_INITIALIZE_STATE`) is intentional.

### Compiler flags
- Default `WARN_FLAGS`: `-Wall -Wextra -Werror` (the `-Werror` may need dropping on old compilers).
- Default `HARDEN_FLAGS`: `-fstack-protector -fstrict-aliasing -D_FORTIFY_SOURCE=2 -O1`.
- All source compiled with `-fPIC`; all binaries linked with `-pie -fPIE`.
- `_FILE_OFFSET_BITS=64` is always defined for large-partition support.
- `dislocker-fuse` requires `FUSE_USE_VERSION=314`.

### Platform guards
Platform-specific code is guarded by `__LINUX`, `__DARWIN`, `__FREEBSD` (uppercase, set by CMake from `CMAKE_SYSTEM_NAME`). On Darwin, `iconv` is linked explicitly and `-Wconversion` is omitted.

### File header convention
Every `.c` and `.h` file begins with the Emacs mode line:
```c
/* -*- coding: utf-8 -*- */
/* -*- mode: c -*- */
```
