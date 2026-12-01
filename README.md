# libnode Build Toolchain

Build [Node.js](https://nodejs.org/) as a shared library (`libnode`) for Windows and Linux via GitHub Actions.

## What is libnode?

When Node.js is built with `--shared`, it produces a shared library (`libnode`) instead of the `node` executable. This allows embedding Node.js into other applications.

## Output Artifacts

Each build produces the following archives, uploaded to a GitHub Release:

| Archive | Platform | Contents |
|---------|----------|----------|
| `libnode-linux-x64.tar.gz` | Linux x86_64 | `libnode.so.<NODE_MODULE_VERSION>` |
| `libnode-linux-x86.tar.gz` | Linux x86 (v22 only) | `libnode.so.<NODE_MODULE_VERSION>` |
| `libnode-windows-x64.zip` | Windows x64 | `libnode.dll` + `libnode.lib` |
| `libnode-windows-x86.zip` | Windows x86 (v22 only) | `libnode.dll` + `libnode.lib` |

## Version Requirements

- **Minimum version**: 22
- **Even major only**: 22, 24, 26, ... (odd versions like 23, 25 are rejected)
- **v22**: builds both x64 and x86 for Linux and Windows
- **v24+**: x64 only

### Unsupported versions

The following versions cannot be built as a Windows DLL (shared library) because they
predate an upstream fix ([nodejs/node#63963](https://github.com/nodejs/node/pull/63963)):

- **24.19.0**
- **>= 26.0.0 and < 26.7.0** (i.e. 26.0.0 – 26.6.x)

The fix landed upstream in Node.js **v26.7.0**. For these versions the Windows build
fails at link time: `node_mksnapshot` links `node_base` statically, but its symbols are
compiled as `dllimport` (via `BUILDING_NODE_EXTENSION`), which `lld-link` cannot resolve.

## How to Build

### Option 1: Push a tag (recommended for releases)

```bash
git tag v24.21.0
git push origin v24.21.0
```

Supported tag formats:
- `v22.23.3` → build Node.js 22.23.3
- `libnode-22.23.3` → same, alternative prefix

The workflow will build and create a GitHub Release attached to that tag.

### Option 2: Manual trigger (ad-hoc / testing)

Go to **Actions** → **Build libnode** → **Run workflow**, enter the version (e.g. `24.21.0`).

A release will be created with tag `libnode-v{version}` (e.g. `libnode-v24.21.0`).

## How It Works

```
Push tag / Manual input
        │
        ▼
   validate (version check)
        │
        ├── build-linux x64 (ubuntu-24.04)
        ├── build-linux x86 (ubuntu-24.04, v22 only)
        ├── build-windows x64 (windows-2022)
        └── build-windows x86 (windows-2022, v22 only)
        │
        ▼
   release (create GitHub Release + upload archives)
```

### Build details

- **Linux**: `./configure --shared && make`
  - x86 builds use `-m32` with `gcc-multilib` and apply an OpenSSL assembly patch (`%ifdef` → `#ifdef`, `%endif` → `#endif`)
- **Windows**: `vcbuild.bat dll release <arch>`
  - v24+ uses `clang-cl` compiler
  - v26+ installs Rust toolchain for V8 Temporal support
  - v26+ patches `deps/crates/crates.gyp` to add `-lsynchronization` (`Synchronization.lib`) to the
    link line — the upstream fix from [nodejs/node#67590](https://github.com/nodejs/node/pull/67590).
    The patch is idempotent and skipped automatically for versions without `deps/crates`.

### Known issue: `undefined symbol: WaitOnAddress` while linking `node_mksnapshot` (v26.x)

Symptom (Windows job, v26.x):

```
lld-link: error: undefined symbol: __declspec(dllimport) WaitOnAddress
lld-link: error: undefined symbol: __declspec(dllimport) WakeByAddressSingle
lld-link: error: undefined symbol: __declspec(dllimport) WakeByAddressAll
>>> referenced by ... node_crates.lib(std-...)
```

This is **not** a `windows-2022` runner problem and nothing is missing from the SDK:
`Synchronization.lib` ships in the Windows SDK (`Windows Kits\10\Lib\<ver>\um\{x64,x86}\`) and is
present on the runner. The failure is a Node.js/toolchain interaction:

- v26 builds the Temporal Rust crates (`deps/crates`) into the static library `node_crates.lib`.
- Newer `rustc` implements `std`'s Windows `Mutex`/`RwLock`/`Condvar` with futexes
  (`WaitOnAddress` & co., exported from `Synchronization.lib`).
- `node_crates.lib` is a **static** library, so the final link is done by gyp/msbuild + `lld-link`,
  which never sees rustc's default library list. `crates.gyp` only listed `ntdll` and `userenv`.

Upstream hit exactly this on 2026-11-18 ([issue #67589](https://github.com/nodejs/node/issues/67589))
when its own CI silently built with a newest `rustc` instead of the pinned one; the fix
([#67590](https://github.com/nodejs/node/pull/67590), one line: `'-lsynchronization',`) landed on
`main` on 2026-11-26 and is **not** in `v26.14.0` (nor backported to `v26.x` yet). Builds that use a
newer `rustc` than Node's pinned CI toolchain therefore fail on a pristine v26.x tarball.

Remedies, in order of preference:

1. Apply the patch (what the script does): add `'-lsynchronization'` to the `OS=="win"` `libraries`
   list in `deps/crates/crates.gyp`. Pass `-SkipCratesPatch` to `build-windows.ps1` to disable it.
2. Pin the Rust toolchain to the version Node's own CI uses (`rustup override set 1.86`, see
   `.github/workflows/coverage-windows.yml`) instead of `rustup update` to latest stable —
   older `std` does not use the futex implementation.

## Repository Structure

```
.github/workflows/build-libnode.yml    — Main workflow
scripts/
├── build-linux.sh                      — Linux build script
└── build-windows.ps1                   — Windows build script
```

## Requirements for Local Build

### Linux
- GCC >= 11, make, python3, nasm
- For x86: `gcc-multilib`, `g++-multilib`

### Windows
- Visual Studio 2022 with "Desktop development with C++"
- Python 3.x, NASM
