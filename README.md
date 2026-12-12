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
| ANGLE | — | — | — | — | Excluded until exact binary redistribution terms are verified |

GL4ES binaries are copied unchanged from the pinned ZalithLauncher 2.9.3 source tree. See [manifest.json](manifest.json) and [docs/renderer-sources.json](docs/renderer-sources.json) for source revision and upstream Git blob IDs. The MIT license is retained at [renderers/gl4es/LICENSE](renderers/gl4es/LICENSE).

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

- **No native compilation:** the GitHub Actions workflow validates and packages existing `.so` files only.
- A renderer is available only for ABIs that contain verified binaries.
- SJ Launcher should consume a pinned SJLibraries release, not an unpinned branch head.
- Each package includes a manifest and SHA-256 checksums.
- Java runtimes and Minecraft launch-support libraries are outside this renderer-only repository phase.

## Third-party licenses

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Each third-party component retains its own license; there is no blanket repository license for bundled binaries.
