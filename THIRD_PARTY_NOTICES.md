# Third-Party Notices

SJLibraries redistributes or builds third-party renderer components. These projects retain their own copyrights and license terms. SJLibraries does not relicense third-party code or binaries under a single repository-wide license.

## Renderer projects

| Component | Upstream project | License recorded from upstream | Local license copy |
|---|---|---|---|
| GL4ES | https://github.com/ptitSeb/gl4es | MIT | [renderers/gl4es/LICENSE](renderers/gl4es/LICENSE) |
| Krypton Wrapper (NG-GL4ES) | https://github.com/BZLZHH/NG-GL4ES | MIT (upstream LICENSE includes GL4ES copyright notices and BZLZHH) | [renderers/krypton/LICENSE](renderers/krypton/LICENSE) |
| MobileGlues | https://github.com/MobileGL-Dev/MobileGlues | GNU LGPL 2.1 | [renderers/mobileglues/LICENSE](renderers/mobileglues/LICENSE) |
| Mesa | https://gitlab.freedesktop.org/mesa/mesa | Mixed; component/file-specific licenses | Pending exact binary/component inventory |
| Zink / Kopper | Mesa components / https://github.com/whaltermc/Kopper-Zink | Must be checked against exact source files and bundled dependencies | Pending exact binary/component inventory |
| ANGLE | https://chromium.googlesource.com/angle/angle (binary source: pinned ZalithLauncher 2.9.3 tree) | BSD 3-Clause | [renderers/angle/LICENSE](renderers/angle/LICENSE) |

## Redistribution requirements

- Keep upstream copyright, license, attribution, and NOTICE files with the corresponding component.
- For Mesa and Zink bundles, inspect the exact shipped files and their SPDX identifiers; do not assume one license covers every bundled dependency.
- For LGPL-covered MobileGlues binaries, satisfy the applicable LGPL 2.1 obligations when distributing the binary, including providing the corresponding source and any required relinking materials or a compliant shared-library arrangement.
- Each release must identify exact upstream revisions, build options, included libraries, and checksums.
- Do not publish a renderer package until its binary contents and license obligations have been reviewed.

This file is an attribution index, not legal advice and not a replacement for the full upstream license texts.
