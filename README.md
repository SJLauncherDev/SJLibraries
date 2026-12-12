# SJLibraries

Prebuilt native renderer libraries for SJ Launcher.

## Current verified binaries

| Renderer | arm64-v8a | armeabi-v7a | x86 | x86_64 | Status |
|---|---:|---:|---:|---:|---|
| GL4ES | Yes | Yes | Yes | Yes | Prebuilt binaries added |
| Krypton Wrapper | Yes | — | — | — | Built once in SJLibraries CI from pinned NG-GL4ES source |
| MobileGlues | Yes | — | — | — | Built once in SJLibraries CI; LGPL source archive included |
| Mesa / OSMesa / VirGL / Freedreno | Yes | — | — | — | Pinned ARM64 binaries with license files |
| Zink / Kopper | Yes | — | — | — | Pinned ARM64 bundle, SHA-256 verified, third-party notices included |
| ANGLE | Yes | Yes | Yes | Yes | Pinned BSD-3-Clause binaries verified against Zalith 2.9.3 |

Mesa ARM64 binaries are fetched unchanged from a pinned ZalithLauncher tree; Zink/Kopper ARM64 libraries are taken from a SHA-256-pinned release bundle with the upstream project license and third-party notices. GL4ES and ANGLE binaries are fetched unchanged from the pinned ZalithLauncher 2.9.3 source commit. Krypton Wrapper is built from a pinned NG-GL4ES source revision in this repository's GitHub Actions pipeline; the resulting ARM64 shared library is placed in the release package. SJ Launcher downloads the pinned release and does not compile Krypton or MobileGlues during its own APK build. MobileGlues is currently ARM64-only; its LGPL source and build archive is attached to each release. See [manifest.json](manifest.json) and [docs/renderer-sources.json](docs/renderer-sources.json) for provenance. Component license notices are retained in their folders.

## Layout

```
renderers/
  gl4es/<abi>/libgl4es_114.so
  krypton/arm64-v8a/libng_gl4es.so
  mobileglues/<abi>/
  angle/<abi>/
  mesa/<abi>/
  zink/<abi>/
```

Supported Android ABI directory names:
- `arm64-v8a`
- `armeabi-v7a`
- `x86`
- `x86_64`

## Build and packaging policy

- Native compilation happens in the SJLibraries pipeline only for components that require it (currently Krypton Wrapper and MobileGlues).
- SJ Launcher consumes a pinned SJLibraries release; it does not rebuild the renderer libraries.
- Every packaged ELF is checked against its ABI directory and each release includes a manifest and SHA-256 checksums.
- A renderer is available only for ABIs that contain verified binaries. Mesa and Zink are currently packaged for arm64-v8a only.
- Java runtimes and Minecraft launch-support libraries are outside this renderer-only repository phase.

## Third-party licenses

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Each third-party component retains its own license; there is no blanket repository license for bundled binaries.
