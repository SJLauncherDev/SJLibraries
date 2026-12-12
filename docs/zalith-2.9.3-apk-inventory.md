# Zalith Launcher 2.9.3 APK Native Library Inventory

This document records a static inventory of the user-supplied `lib.zip` extracted from a Zalith Launcher 2.9.3 APK. It is an inspection report, not a grant of redistribution permission.

- Input archive SHA-256: `fa35654bcf330921dff0b806223faa56f0064a1a2e444cc668b45c2d1b0945de`
- ZIP entries: 176 shared libraries across four Android ABI directories.
- No native libraries from this archive are added to this repository by this inventory commit.
- The exact APK variant, APK hash, and upstream source revision for every binary have not yet been independently tied to this extracted archive.

## ABI inventory

| ABI | .so files | ELF class / machine |
|---|---:|---|
| arm64-v8a | 44 | ELF64 / AArch64 |
| armeabi-v7a | 45 | ELF32 / ARM |
| x86 | 38 | ELF32 / Intel 80386 |
| x86_64 | 44 | ELF64 / AMD x86-64 |

## Renderer and supporting libraries observed

| Library | arm64-v8a | armeabi-v7a | x86 | x86_64 |
|---|:---:|:---:|:---:|:---:|
| libgl4es_114.so | Yes | Yes | Yes | Yes |
| libng_gl4es.so | Yes | Yes | Yes | Yes |
| libmobileglues.so | Yes | Yes | Yes | Yes |
| libEGL_angle.so | Yes | Yes | Yes | Yes |
| libGLESv2_angle.so | Yes | Yes | Yes | Yes |
| libEGL_mesa.so | Yes | Yes | Yes | Yes |
| libglapi.so | Yes | Yes | Yes | Yes |
| libglxshim.so | Yes | Yes | Yes | Yes |
| libOSMesa_2121.so | Yes | Yes | No | Yes |
| libOSMesa_2300d.so | Yes | Yes | No | Yes |
| libOSMesa_8.so | Yes | Yes | No | Yes |
| libzink_dri.so | Yes | Yes | Yes | Yes |
| libvirglrenderer_1.so | No | Yes | No | Yes |
| libvirgl_test_server.so | Yes | Yes | No | Yes |
| libvulkan_freedreno.so | Yes | No | No | No |
| libepoxy_0.so | No | Yes | No | Yes |
| libc++_shared.so | Yes | Yes | Yes | Yes |
| libshaderconv.so | Yes | Yes | Yes | Yes |
| libspirv-cross-c-shared.so | Yes | Yes | Yes | Yes |

## Dependency observations

ELF dynamic-section inspection found these non-system shared-library dependencies among the renderer candidates:

- `libEGL_mesa.so` needs `libglapi.so`, `libcutils.so`, `libnativewindow.so`, and `libsync.so` in addition to Android system libraries.
- `libzink_dri.so` needs `libglapi.so`, `libcutils.so`, and `libsync.so`.
- `libshaderconv.so` needs `libc++_shared.so`.
- `libvirglrenderer_1.so` needs `libepoxy_0.so`.
- ANGLE's two observed libraries declare Android system-library dependencies in their ELF dynamic sections.

These dependencies must be packaged/loaded in a compatible way and verified at runtime. An ELF architecture match alone does not establish that a backend will run on every Android device.

## Redistribution gate

Before copying any APK-extracted binary into SJLibraries or distributing it in SJ Launcher:

1. Identify the exact upstream project, source revision, build configuration, and binary provenance.
2. Review the license and notices for each component and each bundled dependency.
3. For LGPL components, prepare the corresponding source and satisfy applicable relinking/source obligations.
4. For Mesa/Zink, check component-level SPDX/license notices; do not apply one blanket license to the whole set.
5. For ANGLE, verify the exact build's third-party notices and redistribution terms.
6. Record per-file SHA-256 values and rerun ABI/dependency validation in CI.

## Current status

- Inventory and ELF architecture checks: completed.
- Dependency-name inspection: completed for the listed renderer candidates.
- Per-binary source provenance and license audit: pending.
- Binary redistribution into SJLibraries: not performed.
- SJ Launcher APK integration and runtime tests: pending.

Java runtimes are intentionally out of scope for this renderer-only phase.
