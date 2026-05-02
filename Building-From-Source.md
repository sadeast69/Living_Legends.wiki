# Building From Source

This page explains how to build **World Remembers: Living Legends** from source.

The project uses Gradle and is split into three modules:

- `common`
- `fabric`
- `neoforge`

## Requirements

You need:

- Java 21 or newer;
- Git;
- a terminal;
- internet access for Gradle dependency downloads.

The repository includes the Gradle wrapper, so you do not need to install Gradle separately.

## Supported build targets

| Target | Value |
| --- | --- |
| Minecraft | `1.21.1` |
| Java | `21` |
| Fabric Loader | `0.16.14` |
| Fabric API | `0.116.11+1.21.1` |
| NeoForge | `21.1.227` |
| Mod version | `1.0.0` |
| Mod id | `living_legends` |

These values are defined in `gradle.properties`.

## Repository modules

| Module | Purpose |
| --- | --- |
| `common` | Shared game logic and data models |
| `fabric` | Fabric build and loader-specific code |
| `neoforge` | NeoForge build and loader-specific code |

The final playable jars are produced by the loader modules, not by `common`.

## Clone the repository

    git clone https://github.com/sadeast69/Living_Legends.git
    cd Living_Legends

## Build everything

On Linux or macOS:

    ./gradlew build

On Windows PowerShell or Command Prompt:

    .\gradlew.bat build

This builds:

- `common`
- `fabric`
- `neoforge`

## Build only Fabric

On Linux or macOS:

    ./gradlew :fabric:build

On Windows:

    .\gradlew.bat :fabric:build

The Fabric jar is created in:

    fabric/build/libs/

Expected main artifact:

    living_legends-fabric-1.0.0.jar

## Build only NeoForge

On Linux or macOS:

    ./gradlew :neoforge:build

On Windows:

    .\gradlew.bat :neoforge:build

The NeoForge jar is created in:

    neoforge/build/libs/

Expected main artifact:

    living_legends-neoforge-1.0.0.jar

## Build outputs

Typical output folders:

| Path | Contents |
| --- | --- |
| `fabric/build/libs/` | Fabric jar and source jar |
| `neoforge/build/libs/` | NeoForge jar and source jar |
| `common/build/libs/` | Common module artifacts |

For publishing or manual testing, use the loader-specific jars from `fabric/build/libs/` and `neoforge/build/libs/`.

## Clean build

To delete old build outputs and rebuild everything:

    ./gradlew clean build

On Windows:

    .\gradlew.bat clean build

Use this before preparing release artifacts.

## Java version check

To check your Java version:

    java -version

The output should show Java 21 or newer.

If Gradle uses the wrong Java version, configure your `JAVA_HOME` environment variable to point to a Java 21 JDK.

## Windows notes

On Windows, use:

    .\gradlew.bat build

instead of:

    ./gradlew build

If the project is inside a synced folder such as OneDrive and Gradle reports locked cache files or access denied errors, move the repository to a normal local folder or set a temporary Gradle user home.

PowerShell example:

    $env:GRADLE_USER_HOME = Join-Path $env:TEMP 'living-legends-gradle-home'
    .\gradlew.bat clean build --no-daemon

## Running Fabric from the development environment

Fabric Loom usually provides development run tasks.

Common commands:

    ./gradlew :fabric:runClient
    ./gradlew :fabric:runServer

On Windows:

    .\gradlew.bat :fabric:runClient
    .\gradlew.bat :fabric:runServer

Use these for quick Fabric-side development testing.

## Running NeoForge from the development environment

The current NeoForge module is primarily set up for building the jar.

If dedicated NeoForge run tasks are not available in your local Gradle task list, test the built NeoForge jar in a normal Minecraft launcher profile or on a local NeoForge server.

To list available tasks:

    ./gradlew :neoforge:tasks

On Windows:

    .\gradlew.bat :neoforge:tasks

## Installing built jars for manual testing

### Fabric client

Install:

- Minecraft `1.21.1`
- Fabric Loader `0.16.14` or compatible
- Fabric API `0.116.11+1.21.1` or compatible

Then copy:

    fabric/build/libs/living_legends-fabric-1.0.0.jar

into the client `mods` folder.

### NeoForge client

Install:

- Minecraft `1.21.1`
- NeoForge `21.1.x`

Then copy:

    neoforge/build/libs/living_legends-neoforge-1.0.0.jar

into the client `mods` folder.

### Dedicated server

Use the jar matching the server loader:

- Fabric server: use the Fabric jar and Fabric API.
- NeoForge server: use the NeoForge jar.

Do not install both loader jars at the same time.

## Quick smoke test after building

After launching a test world, run:

    /places debug selftest
    /places debug validate
    /places debug config validate

For compat registry checks, run:

    /places debug compat summary

Then test basic gameplay behavior:

1. Create or discover a named place.
2. Enter the place and confirm the title overlay appears.
3. Open the World Journal item.
4. Rename a place if you have permission.
5. Delete and restore a place if you have permission.
6. Restart the world and confirm data persists.

## Common problems

### Gradle cannot download dependencies

Check internet access and retry:

    ./gradlew build --refresh-dependencies

On Windows:

    .\gradlew.bat build --refresh-dependencies

### Wrong Java version

Use Java 21 or newer.

If multiple Java versions are installed, set `JAVA_HOME` to a Java 21 JDK.

### Access denied in Gradle cache on Windows

This can happen in synced folders or locked cache directories.

Try:

    $env:GRADLE_USER_HOME = Join-Path $env:TEMP 'living-legends-gradle-home'
    .\gradlew.bat build --no-daemon

### Built jar does not appear

Check the loader-specific build folder:

    fabric/build/libs/
    neoforge/build/libs/

The `common` module is not the final mod jar used by players.

## Before submitting changes

Before opening a pull request, run:

    ./gradlew clean build

Then manually test the loader affected by your change.

For runtime systems, also run:

    /places debug selftest
    /places debug validate