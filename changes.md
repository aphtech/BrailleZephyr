# Changes — Gradle / Java 25 modernization

## Gradle
- Gradle wrapper updated from **8.5** to **9.9.4** (`gradle/wrapper/gradle-wrapper.properties` and the `wrapper` task in `build.gradle`). Gradle 9.1.0+ is required to run builds on Java 25.
- Added `networkTimeout` and `validateDistributionUrl` to the wrapper properties.
- After pulling this branch, run `./gradlew wrapper --gradle-version 9.9.4` once to also refresh the `gradlew` scripts and wrapper jar to the 9.x versions (the 8.5 launcher scripts remain compatible with the 9.9.4 distribution, but refreshing keeps everything in sync).

## Java 25+ compatibility
- `compileJava.options.release` bumped from **17** to **25**. Building now requires a JDK 25 or newer (this matches the previous intent of building with the newest JDK; the earlier toolchain-based attempt remains reverted).
- CI now provisions **Temurin JDK 25** on all three OS jobs.

## Dependencies and plugins
- `org.panteleyev.jpackageplugin` **1.6.0 → 2.1.1** (compatible with Gradle 9; same API for this build).
- JNA (buildscript, used only for OS/arch detection in the script) **5.14.0 → 5.17.0**.
- Eclipse SWT **3.124.+ → 3.130.0** (current release).

## Gradle 9 API fixes in build.gradle
- The jpackage configuration keeps `application.applicationDefaultJvmArgs.asList()`: under Gradle 9.9.4 the property is still a plain `List<String>` (an initial attempt to use `.get()` for a `ListProperty` failed at configuration time in CI and was reverted).
- No `rom()`/`from()` typo exists in the committed `build.gradle` (lines 90–110 use `from(defaultManifest)` correctly). If your local copy shows `rom(`, it is an uncommitted local edit; the file here is correct.

## Restored all-platform distribution builds (`allJars`)
The build previously only produced a single local-platform jar plus a jpackage installer, while the README still documented the old `linux64Jar`/`allJars` tasks. Those tasks are restored in modern form:

- Six self-contained fat-jar tasks, each bundling the matching SWT 3.130.0 runtime:
  - `linux64Jar` → `BrailleZephyr-linux-x86_64-1.0.jar`
  - `linuxArm64Jar` → `BrailleZephyr-linux-aarch64-1.0.jar`
  - `win64Jar` → `BrailleZephyr-win-x86_64-1.0.jar`
  - `winArm64Jar` → `BrailleZephyr-win-aarch64-1.0.jar`
  - `macxJar` → `BrailleZephyr-macosx-x86_64-1.0.jar`
  - `macArmJar` → `BrailleZephyr-macosx-aarch64-1.0.jar`
- `allJars` builds the main jar plus all six platform jars.
- Platform jar tasks strip JAR signature files (`META-INF/*.SF`, `*.DSA`, `*.RSA`, `*.EC`) from the bundled SWT runtime; the Eclipse SWT jars are signed and merging them into a fat jar otherwise fails at startup with `SecurityException: Invalid signature file digest for Manifest main attributes`.
- Platform jar manifests carry `SWT-OS` / `SWT-Arch` attributes matching the bundled runtime (`linux`/`macosx`/`win32` × `x86_64`/`aarch64`). SWT's `Library.isLoadable()` checks these against the running JVM's `os.name`/`os.arch`; without them a merged fat jar fails at startup with "Libraries for platform gtk cannot be loaded because of incompatible environment". (The original SWT platform jars carry the same attributes, which are lost when their classes are merged into a fat jar.)
- The 32-bit targets (`linux32Jar`, `win32Jar`) are gone: Eclipse SWT stopped publishing 32-bit x86 artifacts in recent releases, so they cannot be built against SWT 3.130.0. This is documented in the README.
- jpackage installer builds (`jpackage` task) are unchanged in behavior and cannot cross-compile; the CI workflow keeps building per-OS installers (Linux, Windows, macOS — `macos-latest` is Apple Silicon, producing the aarch64 image) and the Linux job now also runs `allJars` and uploads `build/libs` as a `BrailleZephyr-jars` artifact so all platform jars are produced on every CI run.

## CI workflow (.github/workflows/gradle.yml)
- `actions/checkout` v4 → v5, `actions/setup-java` v3 → v6 (JDK 21 → 25), `gradle/gradle-build-action` v2.6.0 → `gradle/actions/setup-gradle` v6, `actions/upload-artifact` v3 → v7 (v3 is long disabled on GitHub).
- `setup-gradle` v6 removed the `arguments` parameter, so Gradle is now invoked directly with explicit `./gradlew jpackage allJars` (Linux), `./gradlew.bat jpackage` (Windows), and `./gradlew jpackage` (macOS) run steps after the setup step.
- Linux job builds and uploads all platform jars in addition to the installer.
- macOS job renamed to "Build MacOSX" since `macos-latest` runners are ARM64.

## Documentation
- `README.md` Building section updated: current platform jar tasks, `allJars`, the `jpackage` task with its per-OS limitation, and a note about dropped 32-bit targets.

## Windows installer note
- jpackage on Windows uses the WiX Toolset found on the machine.  With WiX 7 (and v6), `wix.exe` refuses to run until its OSMF EULA is accepted (`error WIX7015`); accept it with `wix.exe eula accept wix7`, or install WiX 3.14 instead.  CI is unaffected because GitHub's Windows runners ship WiX 3.x. Documented in docs/USER_GUIDE.md.

## Linux AppImage
- New `appImageJpackage` task: a second `JPackageTask` producing an unpacked jpackage application image (`build/appimage/BrailleZephyr`), separate from the `jpackage` installer task.
- New `appImage` task (Linux only): stages `AppRun`, `braillezephyr.desktop`, and the 256x256 icon into the application image, then runs `appimagetool` to emit `build/dist/BrailleZephyr-x86_64.AppImage`. Requires `appimagetool` to be installed (Debian/Ubuntu: `apt install appimagetool`; Fedora: `dnf install appimagetool`; RHEL: from EPEL or the AppImageKit release download). A clear error with install instructions is raised when it is missing, and `-Dappimagetool=/path/to/AppRun` overrides the executable location.
- The Linux CI job installs `appimagetool`, runs `appImage`, and uploads `build/dist/*.AppImage` as a `BrailleZephyr-appimage` artifact.

## Verification
- First CI run failed because `gradle/actions/setup-gradle@v6` no longer supports the `arguments` parameter; the workflow was fixed to call `./gradlew` directly. Subsequent runs on this branch exercise the full build (JDK 25 + Gradle 9.9.4).
