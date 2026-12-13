# Third-Party Notices

SJLibraries redistributes or builds third-party renderer components. These projects retain their own copyrights and license terms. SJLibraries does not relicense third-party code or binaries under a single repository-wide license.

## Renderer projects

| Component | Upstream project | License recorded from upstream | Local license copy |
|---|---|---|---|
| GL4ES | https://github.com/ptitSeb/gl4es | MIT | [renderers/gl4es/LICENSE](renderers/gl4es/LICENSE) |
| Krypton Wrapper (NG-GL4ES) | https://github.com/BZLZHH/NG-GL4ES | MIT (upstream LICENSE includes GL4ES copyright notices and BZLZHH) | [renderers/krypton/LICENSE](renderers/krypton/LICENSE) |
| MobileGlues | https://github.com/MobileGL-Dev/MobileGlues | GNU LGPL 2.1 | [renderers/mobileglues/LICENSE](renderers/mobileglues/LICENSE); release asset `MobileGlues-LGPL-source.tar.gz` |
| Mesa ARM64 bundle | https://github.com/ZalithLauncher/ZalithLauncher2 (pinned source tree) | Mesa MIT notice plus included LGPL-2.1 notice; retain both and the upstream notices | [renderers/mesa/](renderers/mesa/) |
| Zink / Kopper ARM64 bundle | https://github.com/LXK-98/zalith-voxy and https://github.com/whaltermc/Kopper-Zink | Upstream Kopper-Zink MIT license, Mesa MIT notice, and bundled third-party notices | [renderers/zink/](renderers/zink/) |
| ANGLE | https://chromium.googlesource.com/angle/angle (binary source: pinned ZalithLauncher 2.9.3 tree) | BSD 3-Clause | [renderers/angle/LICENSE](renderers/angle/LICENSE) |

## Redistribution requirements

- Keep upstream copyright, license, attribution, and NOTICE files with the corresponding component.
- Mesa and Zink ARM64 packages retain the source project's license and notice files. Mesa is a multi-component project: keep both the supplied MIT and LGPL-2.1 notices and review the exact binary inventory before adding further components.
- For LGPL-covered MobileGlues binaries, the versioned SJLibraries release includes the pinned MobileGlues/plugin source and build scripts as `MobileGlues-LGPL-source.tar.gz`; preserve this source asset alongside each redistributed binary and review any additional LGPL 2.1 relinking requirements for the final app packaging.
- Each release must identify exact upstream revisions, build options, included libraries, and checksums. The Zink prebuilt archive is SHA-256 pinned; Mesa files are verified by upstream Git blob IDs.
- Do not publish a renderer package until its binary contents and license obligations have been reviewed.

This file is an attribution index, not legal advice and not a replacement for the full upstream license texts.

## Android OpenJDK runtimes

Java 8, 17, 21 and 25 ARM64 runtime archives are redistributed unchanged from the pinned ZalithLauncher source tree. Their source revision, build references, and redistribution notes are documented in [docs/OPENJDK-RUNTIME-NOTICES.md](docs/OPENJDK-RUNTIME-NOTICES.md) and [docs/runtime-sources.json](docs/runtime-sources.json).

Preserve the `legal/` directory and all license/copyright notices contained in the original runtime archives. OpenJDK core components generally use GPL-2.0 with the Classpath Exception, while bundled components may use other licenses. The runtime notices inside each archive govern the corresponding components; this repository does not relicense them.
