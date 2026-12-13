# Android OpenJDK Runtime Notices

SJLibraries redistributes the following Android-compatible OpenJDK runtime archives unchanged for ARM64:

- Java 8
- Java 17
- Java 21
- Java 25

## Runtime binary provenance

The runtime archives are extracted from the official Zalith Launcher 2 Universal APK release:

- Project: https://github.com/ZalithLauncher/ZalithLauncher2/releases
- Release: `2.9.3`
- Asset: `ZalithLauncher-2.9.3.apk`
- Asset type: Universal APK (contains multiple Android ABIs)

SJLibraries CI extracts the Java 8, 17, 21 and 25 runtime archive entries needed for ARM64. It records the source APK SHA-256 and exact APK entry names in `runtime-manifest.json`, validates the extracted XZ/TAR contents, and generates SHA-256 checksums. No JDK compilation or runtime binary modification occurs.

## License and source notices

OpenJDK and the bundled runtime components are distributed under their respective upstream licenses. OpenJDK core components are generally licensed under GPL version 2 with the Classpath Exception; individual bundled components may have different terms. **Do not remove or modify the `legal/` notices contained in the runtime archives.** Those notices are part of the redistributed runtime and remain authoritative for each component.

The Android OpenJDK build scripts and their source references are linked above. The runtime archives are provided as prebuilt binaries for compatibility with Android launchers; this repository does not claim ownership of OpenJDK or third-party runtime components.

The source launcher project is GPL-3.0. Its license is separate from the licenses of the OpenJDK runtime binaries.

This notice is an attribution guide, not legal advice. Review the complete notices included in each runtime before redistributing modified or additional runtime components.
