# SJLibraries

Prebuilt native renderer libraries for SJ Launcher.

## Scope

This repository stores **renderer libraries only** in this phase. Minecraft launch/runtime native libraries are intentionally out of scope and will be added in a later phase.

## Layout

```
renderers/
  gl4es/<abi>/
  krypton/<abi>/
  mobileglues/<abi>/
  angle/<abi>/
  mesa/<abi>/
  zink/<abi>/
```

Supported ABI directory names:
- `arm64-v8a`
- `armeabi-v7a`
- `x86`
- `x86_64`

## Important

The ABI folders are placeholders until verified prebuilt `.so` files are added. Do not package an empty folder or treat a renderer as available until its required libraries and dependencies have been built and checked for that ABI.

Keep each renderer's upstream version, source revision, license, build options, required companion libraries, and SHA-256 checksums in `manifest.json`.

SJ Launcher should consume a pinned release/tag rather than an unpinned branch head.

## Third-party licenses

Each renderer keeps its upstream license text in its own folder where verified. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and redistribution notes. Third-party components retain their original licenses; the repository does not apply one blanket license to them.
