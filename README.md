# BrailleZephyr


## Documentation
For instructions on installing and using BrailleZephyr, see the
[User Guide](docs/USER_GUIDE.md).


## Licence
BrailleZephyr is licenced under the Apache 2.0 licence.  A copy of the licence is included with the software.  For details see the file LICENCE-2.0.txt.

The BrailleZephyr fonts are licenced under the SIL Open Font License 1.1.  A copy of the licence is included with the software.  For details see the file OFL.txt.


## Building
Gradle is the build system for BrailleZephyr.  Gradle does not need to be installed as there is a wrapper that is included with the software that will download Gradle automatically.  You issue build tasks using the wrapper script, which is gradlew on *nix systems and gradlew.bat on Windows systems.

Use the commands below to build the specific jar file for your platform.  The jar files are fat jars and should not need any additional dependencies to be self-contained.

To build a jar file for a specific platform:
```
./gradlew linux64Jar
./gradlew linuxArm64Jar
./gradlew win64Jar
./gradlew winArm64Jar
./gradlew macxJar
./gradlew macArmJar
```

To build all jars for all supported platforms:
```
./gradlew allJars
```

Note that the 32-bit x86 jar targets (linux32Jar and win32Jar) are no longer provided because Eclipse SWT dropped 32-bit support in recent releases.

To build a native installer for the platform you are running on using jpackage:
```
./gradlew jpackage
```
The resulting installer or application image is written to build/dist.  jpackage cannot cross-compile, so this only produces a distribution for the current operating system and architecture.  The CI workflow builds the Linux, Windows, and macOS installers, the Linux AppImage, and all platform jars automatically.

On Linux you can also build an AppImage (requires appimagetool to be installed, see the [User Guide](docs/USER_GUIDE.md)):
```
./gradlew appImage
```
The result is written to build/dist/BrailleZephyr-x86_64.AppImage.  This task is only performed on Linux.  If appimagetool is installed somewhere else, pass its location with -Dappimagetool=/path/to/AppRun.  See the [User Guide](docs/USER_GUIDE.md) for where to find pre-built distributions and how to run them.

Other tasks include:

To build BrailleZephyr:
```
./gradlew build
```

To build and run BrailleZephyr:
```
./gradlew run
```

To clean the distribution:
```
./gradlew clean
```

To obtain a complete list of tasks available:
```
./gradlew tasks --all
```

## Miscellaneous

Margin bell:
http://www.freesound.org/people/ramsamba/sounds/318687/

End of Line bell:
https://www.freesound.org/people/Neotone/sounds/75338/

Page bell:
https://www.freesound.org/people/anbo/sounds/34456/
