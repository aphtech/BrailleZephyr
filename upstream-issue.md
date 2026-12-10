# Proposal: Update build to Gradle 9.9.4 / Java 25 and restore all-platform jar builds

> Copy the text below this line into an issue or pull request against
> [aphtech/BrailleZephyr](https://github.com/aphtech/BrailleZephyr).

---

## Summary

This updates the build system to current tooling and brings back the
documented cross-platform jar builds:

- **Gradle 8.5 → 9.9.4** (wrapper + `wrapper` task). Gradle 9.1.0 or newer is
  required to run builds on a Java 25 JDK.
- **Java 17 → Java 25**: `compileJava.options.release = 25`; CI provisions
  Temurin JDK 25 on all three OS jobs.
- **jpackage plugin 1.6.0 → 2.1.1**, **JNA 5.14.0 → 5.17.0** (buildscript only),
  **Eclipse SWT 3.124.+ → 3.130.0**.
- **Gradle 9 compatibility**: the workflow now calls `./gradlew` directly
  because `gradle/actions/setup-gradle@v6` removed its `arguments` parameter;
  `applicationDefaultJvmArgs` is still a plain `List<String>` under Gradle
  9.9.4, so `asList()` in the jpackage configuration is kept.
- **`allJars` restored**: the README documents `linux64Jar`/`allJars`, but
  those tasks were dropped when jpackage was introduced. They are restored in
  modern form as fat jars bundling the matching SWT runtime:
  - `linux64Jar` — Linux x86_64
  - `linuxArm64Jar` — Linux aarch64
  - `win64Jar` — Windows x86_64
  - `winArm64Jar` — Windows aarch64
  - `macxJar` — macOS x86_64
  - `macArmJar` — macOS aarch64
- The 32-bit targets (`linux32Jar`, `win32Jar`) are intentionally not
  restored: Eclipse SWT no longer publishes 32-bit x86 artifacts, so they
  cannot be built against SWT 3.130.0.
- The platform jars handle two SWT fat-jar pitfalls: signed SWT jars are
  stripped of `META-INF/*.SF|*.DSA|*.RSA` (avoids
  `SecurityException: Invalid signature file digest` at startup), and each
  jar's manifest gets `SWT-OS`/`SWT-Arch` attributes matching the bundled
  runtime (avoids SWT's "Libraries for platform gtk cannot be loaded because
  of incompatible environment" from `Library.isLoadable()`).
- **CI**: `actions/checkout` v5, `actions/setup-java` v6 (JDK 25),
  `gradle/actions/setup-gradle` v6, `actions/upload-artifact` v7. The Linux
  job runs `jpackage allJars` and uploads `build/libs` as a
  `BrailleZephyr-jars` artifact so all platform jars are produced on every
  run; the Windows and macOS jobs keep building the native installers
  (jpackage cannot cross-compile).
- **Linux AppImage**: a new `appImage` task wraps a jpackage application
  image (`appImageJpackage`) with `AppRun`, a desktop entry, and an icon,
  then runs `appimagetool` to emit `build/dist/BrailleZephyr-x86_64.AppImage`.
  The Linux CI job installs `appimagetool` and uploads the result as an
  artifact. (jpackage itself cannot produce the AppImage format.)
- **README** Building section updated to document both the jar builds and the
  `jpackage` installer builds, including the per-OS limitation.

## Verification

All three CI jobs pass on JDK 25 + Gradle 9.9.4:

- Build Linux X86_64 (`jpackage allJars`) — pass
- Build Windows X86_64 (`jpackage`) — pass
- Build MacOSX, ARM64 (`jpackage`) — pass

Artifacts produced per run: `BrailleZephyr-linux`, `BrailleZephyr-windows`,
`BrailleZephyr-macosx` installers plus `BrailleZephyr-jars` (main jar and all
six platform fat-jars).

## Notes

- A working implementation of all of the above is available on the fork
  branch `vibe/gradle-java25-3e1534` in
  [mrhunsaker/BrailleZephyr](https://github.com/mrhunsaker/BrailleZephyr) and
  can be referenced or cherry-picked for an upstream pull request.
- Full change details are in `changes.md` on that branch.
