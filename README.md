# SJLibraries

Prebuilt native renderer libraries for SJ Launcher.

## Current verified binaries

| Renderer | arm64-v8a | armeabi-v7a | x86 | x86_64 | Status |
|---|---:|---:|---:|---:|---|
| GL4ES | Yes | Yes | Yes | Yes | Prebuilt binaries added |
| Krypton Wrapper | — | — | — | — | Pending verified prebuilt binaries |
| MobileGlues | — | — | — | — | Pending verified prebuilt binaries and LGPL distribution materials |
| Mesa / OSMesa | — | — | — | — | Pending component-level license review |
| Zink / Kopper | — | — | — | — | Pending exact dependency/license review |
| ANGLE | Yes | Yes | Yes | Yes | Pinned BSD-3-Clause binaries verified against Zalith 2.9.3 |

GL4ES and ANGLE binaries are fetched unchanged by GitHub Actions from the pinned ZalithLauncher 2.9.3 source commit. The workflow verifies every upstream Git blob ID and ELF ABI before packaging. See [manifest.json](manifest.json) and [docs/renderer-sources.json](docs/renderer-sources.json) for provenance. Their MIT and BSD-3-Clause notices are retained in the component folders.

## Layout

```
renderers/
  gl4es/<abi>/libgl4es_114.so
  krypton/<abi>/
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

- **No native compilation:** GitHub Actions downloads pinned prebuilt `.so` files, verifies upstream Git blob IDs and ELF ABIs, then packages them.
- A renderer is available only for ABIs that contain verified binaries.
- SJ Launcher should consume a pinned SJLibraries release, not an unpinned branch head.
- Each package includes a manifest and SHA-256 checksums.
- Java runtimes and Minecraft launch-support libraries are outside this renderer-only repository phase.

## Third-party licenses

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Each third-party component retains its own license; there is no blanket repository license for bundled binaries.
