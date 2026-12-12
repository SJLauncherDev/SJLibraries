# Zalith Launcher 2.9.3 Renderer License and Dependency Audit

Input: user-supplied `lib.zip`
SHA-256: `fa35654bcf330921dff0b806223faa56f0064a1a2e444cc668b45c2d1b0945de`

This is a preliminary review of the APK-extracted native library bundle. It does not establish that every binary was built from the currently published upstream source, and it is not legal advice.

## Upstream license information

| Component | Upstream license information | Audit status for extracted APK binaries |
|---|---|---|
| GL4ES | MIT | Existing SJLibraries entry has pinned source-tree provenance and retained license; still preserve upstream notices. |
| NG-GL4ES / Krypton | MIT for GL4ES, gl4es-114-extra and NG-GL4ES changes; third-party components have separate licenses | Project license identified; exact APK binary revision/build provenance not yet matched. |
| MobileGlues | LGPL-2.1; README also lists third-party components under Apache-2.0, MIT, BSD-2-Clause and Boost terms | License identified; exact APK binary revision/source and LGPL distribution materials not yet verified. |
| ANGLE | BSD-3-Clause in ZalithLauncher2's open-source component list | Project-level license identified; exact binary build notices and provenance still required. |
| Mesa / OSMesa / Zink | Mesa is listed as MIT by ZalithLauncher2, but the Mesa project contains components and dependencies that must be checked individually | Do not assume one project-level entry covers every extracted object or linked dependency; exact binary provenance and component notices pending. |

References:
- ZalithLauncher2 open-source library list: https://github.com/ZalithLauncher/ZalithLauncher2
- MobileGlues project and third-party components: https://github.com/MobileGL-Dev/MobileGlues
- NG-GL4ES license and third-party components: https://github.com/BZLZHH/NG-GL4ES

## ELF dependency inspection

The following DT_NEEDED entries were observed in the ARM64 candidates. Android platform libraries are omitted from the "additional packaged candidates" column.

| Candidate | Additional packaged candidates observed |
|---|---|
| `libEGL_mesa.so` | `libglapi.so`, `libcutils.so`, `libnativewindow.so`, `libsync.so` |
| `libzink_dri.so` | `libcutils.so`, `libsync.so`, `libglapi.so` |
| `libshaderconv.so` | `libc++_shared.so` |
| `libvirglrenderer_1.so` | No DT_NEEDED entries reported by readelf in the inspected ARM64 directory; do not infer absence of runtime/dlopen dependencies. |
| `libEGL_angle.so` | No non-platform DT_NEEDED entry observed in the inspected ARM64 directory. |
| `libGLESv2_angle.so` | No non-platform DT_NEEDED entry observed in the inspected ARM64 directory. |
| `libmobileglues.so` | No non-platform DT_NEEDED entry observed in the inspected ARM64 directory. |
| `libng_gl4es.so` | No non-platform DT_NEEDED entry observed in the inspected ARM64 directory. |

This is a static dependency-name inspection only. It does not prove successful loading on Android; libraries may use `dlopen`, JNI registration, symbol lookup, or device-specific graphics interfaces.

## ABI coverage from the supplied archive

| Library | arm64-v8a | armeabi-v7a | x86 | x86_64 |
|---|:---:|:---:|:---:|:---:|
| libgl4es_114.so | Yes | Yes | Yes | Yes |
| libng_gl4es.so | Yes | Yes | Yes | Yes |
| libmobileglues.so | Yes | Yes | Yes | Yes |
| libEGL_angle.so | Yes | Yes | Yes | Yes |
| libGLESv2_angle.so | Yes | Yes | Yes | Yes |
| libEGL_mesa.so | Yes | Yes | Yes | Yes |
| libglapi.so | Yes | Yes | Yes | Yes |
| libOSMesa_2121.so | Yes | Yes | No | Yes |
| libOSMesa_2300d.so | Yes | Yes | No | Yes |
| libOSMesa_8.so | Yes | Yes | No | Yes |
| libzink_dri.so | Yes | Yes | Yes | Yes |
| libvirglrenderer_1.so | No | Yes | No | Yes |
| libepoxy_0.so | No | Yes | No | Yes |
| libc++_shared.so | Yes | Yes | Yes | Yes |

## Release gate

Do not copy APK-extracted binaries into a distributable SJLibraries release until all of the following are recorded:

1. Exact upstream source revision and build provenance for each binary.
2. Applicable license and copyright notices for each component and bundled dependency.
3. LGPL source/relinking compliance materials for MobileGlues and any other LGPL components included.
4. Per-ABI SHA-256 checksums and ELF machine validation.
5. Runtime load tests on supported Android versions and devices.

## Result

- Preliminary license references gathered: yes.
- ARM64 DT_NEEDED inspection: yes.
- Exact APK binary-to-source provenance: pending.
- Complete third-party notice bundle: pending.
- Binary redistribution to SJLibraries: not performed.
- SJ Launcher integration: not performed.

Renderer-only scope remains in effect. Java runtimes are excluded from this phase.


## Pinned ZalithLauncher 2.9.3 source comparison

The official source repository was checked at commit `a82ffd63b77cac3803132b953c574f49bc32d793` (commit message: `bump version to 2.9.3`). The supplied archive's renderer binaries were compared using Git's blob SHA-1 calculation against the exact files tracked by that commit.

| Component files | arm64-v8a | armeabi-v7a | x86 | x86_64 | Result |
|---|:---:|:---:|:---:|:---:|---|
| `libgl4es_114.so` | Match | Match | Match | Match | Exact source-tree byte match |
| `libEGL_angle.so` + `libGLESv2_angle.so` | Match | Match | Match | Match | Exact source-tree byte match |
| `libOSMesa_2121.so`, `libOSMesa_2300d.so`, `libOSMesa_8.so` | Match | Match | Not present | Match | Exact match where upstream files exist; held pending component-level license review |

The ANGLE BSD-3-Clause text is present in the upstream source tree at `ZalithLauncher/src/main/res/raw/angle_license.txt`; the GL4ES MIT text is at `gl4es_license.txt`. The SJLibraries workflow is pinned to this exact commit and checks the upstream Git blob SHA before packaging these two cleared components.

### Items not cleared by this comparison

- `libng_gl4es.so` (Krypton Wrapper) and `libmobileglues.so` are not in the launcher's base `jniLibs` tree. ZalithLauncher loads these as renderer plugins; the binaries in the supplied archive have not been matched to the exact official plugin APK/source build.
- `libEGL_mesa.so` and `libzink_dri.so` are not in the 2.9.3 base `jniLibs` tree. Their bundled dependencies, build provenance and component-level licenses remain unresolved.
- The three OSMesa binaries match upstream bytes, but the generic project-level Mesa notice is not enough to clear every bundled component and dependency for redistribution. They remain out of the release until that review is complete.
- No x86 OSMesa binaries are present in the pinned upstream tree or the supplied archive.

## Updated result

- Exact source-tree byte match: GL4ES, ANGLE, and the three available OSMesa variants.
- Approved for prebuilt packaging in this phase: GL4ES and ANGLE.
- Source matched but held: OSMesa/Mesa.
- Pending plugin-binary provenance and required materials: Krypton Wrapper and MobileGlues.
- Pending dependency and component-license review: Zink/Kopper.
- No renderer binaries have yet been published in a new SJLibraries release; the next GitHub Actions run must validate and package the pinned GL4ES and ANGLE files.
