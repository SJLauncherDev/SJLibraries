# Android OpenJDK Runtime Notices

SJLibraries redistributes the following Android-compatible OpenJDK runtime archives unchanged for ARM64:

- Java 8
- Java 17
- Java 21
- Java 25

## Runtime binary provenance

The universal and ARM64 archive files are copied byte-for-byte from:

- Project: https://github.com/ZalithLauncher/ZalithLauncher2
- Source revision: `7d7578c5542f65751af4f50963fd74aaa6c5bf1c`
- Source directory: `ZalithLauncher/src/main/assets/runtimes/jre-<major>/`

The matching build and packaging references are:

- https://github.com/ZalithLauncher/Android-OpenJDK-Build
- https://github.com/FCL-Team/Android-OpenJDK-Build
- https://github.com/PojavLauncherTeam/android-openjdk-build-multiarch

SJLibraries does not compile or modify these JDK binaries. The packaging workflow verifies each source file against its pinned upstream Git blob ID, validates XZ archives, and records SHA-256 checksums for every release ZIP and its contents.

## License and source notices

OpenJDK and the bundled runtime components are distributed under their respective upstream licenses. OpenJDK core components are generally licensed under GPL version 2 with the Classpath Exception; individual bundled components may have different terms. **Do not remove or modify the `legal/` notices contained in the runtime archives.** Those notices are part of the redistributed runtime and remain authoritative for each component.

The Android OpenJDK build scripts and their source references are linked above. The runtime archives are provided as prebuilt binaries for compatibility with Android launchers; this repository does not claim ownership of OpenJDK or third-party runtime components.

The source launcher project is GPL-3.0. Its license is separate from the licenses of the OpenJDK runtime binaries.

This notice is an attribution guide, not legal advice. Review the complete notices included in each runtime before redistributing modified or additional runtime components.
