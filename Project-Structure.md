# Project Structure

This page describes the repository layout for **World Remembers: Living Legends**.

The project is a multi-loader Minecraft mod with shared logic in `common` and loader-specific implementations in `fabric` and `neoforge`.

## Root layout

    Living_Legends/
      .github/
      common/
      fabric/
      neoforge/
      docs/
      gradle/
      build.gradle
      settings.gradle
      gradle.properties
      gradlew
      gradlew.bat
      README.md
      CHANGELOG.md
      CONTRIBUTING.md
      LICENSE
      COMPAT_API.md
      PORTING_NOTES.md

## Main modules

| Path | Purpose |
| --- | --- |
| `common/` | Shared mod logic used by both loaders |
| `fabric/` | Fabric 1.21.1 implementation |
| `neoforge/` | NeoForge 1.21.1 implementation |
| `docs/` | Public project documentation and examples |
| `.github/` | GitHub issue and pull request templates |
| `gradle/` | Gradle wrapper files |

## `common/`

The `common` module contains loader-neutral game logic.

Important areas:

- world memory models;
- place generation;
- scoring and clustering;
- name generation;
- config model;
- validation;
- compat registry core;
- shared data structures.

Typical package:

    common/src/main/java/com/worldremembers/livinglegends/

Important classes include:

| Class | Purpose |
| --- | --- |
| `WorldRemembersLivingLegends` | Shared constants and common bootstrap logic |
| `WorldMemoryStorageData` | Main world memory data container |
| `WorldMemoryEvent` | Captured memory event model |
| `ScoreEngine` | Scores chunk and event activity |
| `PlaceClusterer` | Groups nearby activity into place candidates |
| `NamedPlaceCreator` | Creates or updates saved named places |
| `NamedPlace` | Saved named place model |
| `PlaceType` | Supported place categories |
| `PlaceCause` | Cause metadata for a place |
| `NameRecipe` | Language-aware generated name representation |
| `NameGenerator` | Generated name creation |
| `WorldMemoryDataValidator` | Storage validation and diagnostics |
| `WorldRemembersCompatRegistries` | Data-driven compat registry storage |
| `WorldRemembersCompatApi` | Shared compat API entry point |

## `common` config package

Config-related code is stored under:

    common/src/main/java/com/worldremembers/livinglegends/config/

Important files:

| Class | Purpose |
| --- | --- |
| `LivingLegendsConfig` | Main config model |
| `LivingLegendsConfigManager` | Config loading and validation |
| `LivingLegendsConfigLoadResult` | Config load result model |
| `ConfigCommentWriter` | Writes readable config comments |
| `SimpleJson` | Lightweight JSON support used by config code |

## `fabric/`

The `fabric` module contains Fabric-specific integration code.

Typical package:

    fabric/src/main/java/com/worldremembers/livinglegends/fabric/

Important responsibilities:

- Fabric entrypoint;
- item registration;
- commands;
- server events;
- persistent state storage;
- networking payloads;
- client title overlay;
- World Journal GUI;
- Mod Menu integration;
- Fabric resource reload for compat data.

Important classes include:

| Class | Purpose |
| --- | --- |
| `WorldRemembersLivingLegendsFabric` | Fabric mod initializer |
| `WorldRemembersLivingLegendsFabricClient` | Fabric client initializer |
| `WorldRemembersLivingLegendsFabricCommands` | Fabric command registration and command logic |
| `WorldRemembersLivingLegendsFabricEvents` | Fabric server event hooks |
| `WorldRemembersLivingLegendsFabricStorage` | Fabric storage bridge |
| `WorldRemembersPersistentState` | Fabric persistent state wrapper |
| `WorldRemembersLivingLegendsFabricNetworking` | Fabric networking registration |
| `WorldJournalItem` | Fabric World Journal item |
| `WorldJournalService` | Server-side journal request handling |
| `WorldJournalScreen` | Fabric client journal GUI |
| `PlaceTitleOverlayRenderer` | Fabric title overlay renderer |
| `WorldRemembersCompatDataLoader` | Fabric compat JSON reload support |

## Fabric resources

Fabric resources are stored under:

    fabric/src/main/resources/

Important paths:

| Path | Purpose |
| --- | --- |
| `fabric.mod.json` | Fabric mod metadata |
| `assets/living_legends/lang/` | Client translations |
| `assets/living_legends/textures/` | Item and GUI textures |
| `assets/living_legends/models/` | Item models |
| `data/living_legends/recipe/` | Recipes |
| `data/living_legends/world_remembers/` | Built-in compat registry JSON |

## `neoforge/`

The `neoforge` module contains NeoForge-specific integration code.

Typical package:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/

Important responsibilities:

- NeoForge `@Mod` entrypoint;
- item registration through `DeferredRegister`;
- commands;
- server events;
- `SavedData` storage;
- Mojmap NBT serialization;
- networking payloads;
- client title overlay;
- World Journal GUI;
- NeoForge resource reload for compat data.

Important classes include:

| Class | Purpose |
| --- | --- |
| `WorldRemembersLivingLegendsNeoForge` | NeoForge mod entrypoint |
| `WorldRemembersLivingLegendsNeoForgeItems` | NeoForge item registration |
| `WorldRemembersLivingLegendsNeoForgeCommands` | NeoForge command registration and command logic |
| `WorldRemembersLivingLegendsNeoForgeEvents` | NeoForge server event hooks |
| `WorldRemembersLivingLegendsNeoForgeStorage` | NeoForge storage bridge |
| `WorldRemembersNeoForgeSavedData` | NeoForge `SavedData` wrapper |
| `WorldRemembersLivingLegendsNeoForgeNbt` | NeoForge NBT serialization |
| `WorldRemembersLivingLegendsNeoForgeNetworking` | NeoForge networking registration |
| `WorldJournalItem` | NeoForge World Journal item |
| `WorldJournalService` | Server-side journal request handling |
| `WorldRemembersCompatDataLoader` | NeoForge compat JSON reload support |

## NeoForge client package

NeoForge client-only code is isolated under:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/client/

Important classes include:

| Class | Purpose |
| --- | --- |
| `WorldJournalScreen` | NeoForge client journal GUI |
| `WorldJournalClient` | NeoForge journal client entry points |
| `PlaceTitleOverlayRenderer` | NeoForge title overlay renderer |
| `PlaceTitleOverlayConfigScreen` | NeoForge title overlay settings screen |
| `WorldRemembersLivingLegendsNeoForgeClientNetworking` | NeoForge client networking |
| `WorldRemembersLivingLegendsNeoForgeClientState` | Client-side journal/title state |

Client-only imports must stay inside client packages or explicit client-only bridges.

## NeoForge network package

NeoForge network payloads are stored under:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/network/

Important classes:

| Class | Purpose |
| --- | --- |
| `PlaceTitleS2CPayload` | Server-to-client title overlay payload |
| `WorldJournalC2SPayload` | Client-to-server journal request payload |
| `WorldJournalS2CPayload` | Server-to-client journal response payload |
| `WorldRemembersLivingLegendsNeoForgeNetworkCodecs` | NeoForge stream codecs |

## NeoForge resources

NeoForge resources are stored under:

    neoforge/src/main/resources/

Important paths:

| Path | Purpose |
| --- | --- |
| `META-INF/neoforge.mods.toml` | NeoForge mod metadata |
| `icon.png` | NeoForge mod icon |
| `assets/living_legends/lang/` | Client translations |
| `assets/living_legends/textures/` | Item and GUI textures |
| `assets/living_legends/models/` | Item models |
| `data/living_legends/recipe/` | Recipes |
| `data/living_legends/world_remembers/` | Built-in compat registry JSON |

## `docs/`

The `docs` folder contains public documentation and examples.

Important files:

| File | Purpose |
| --- | --- |
| `docs/COMMANDS.md` | Command reference |
| `docs/CONFIG.md` | Config documentation |
| `docs/COMPAT_API.md` | Compat API notes |
| `docs/PORTING_NOTES.md` | Porting notes |
| `docs/RELEASE_NOTES.md` | Release notes |
| `docs/RELEASE_PAGE_DRAFT.md` | Draft text for release pages |
| `docs/examples/` | Example configs and data files |

## `.github/`

GitHub project files are stored under:

    .github/

Important paths:

| Path | Purpose |
| --- | --- |
| `.github/pull_request_template.md` | Pull request template |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | Bug report template |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | Feature request template |

## Root Gradle files

| File | Purpose |
| --- | --- |
| `settings.gradle` | Declares included Gradle modules |
| `build.gradle` | Shared build configuration |
| `gradle.properties` | Project and dependency versions |
| `gradlew` | Unix Gradle wrapper |
| `gradlew.bat` | Windows Gradle wrapper |
| `gradle/wrapper/` | Gradle wrapper files |

## Root documentation files

| File | Purpose |
| --- | --- |
| `README.md` | Main public project overview |
| `CHANGELOG.md` | Release changelog |
| `CONTRIBUTING.md` | Contribution guide |
| `LICENSE` | Project license |
| `COMPAT_API.md` | Compatibility API pointer |
| `PORTING_NOTES.md` | Porting notes pointer |

## What belongs where

### Put shared behavior in `common`

Use `common` for:

- scoring rules;
- place generation logic;
- data models;
- name generation;
- config model;
- validation;
- compat registry logic;
- storage data structures.

### Put loader hooks in `fabric` or `neoforge`

Use loader modules for:

- entrypoints;
- event registration;
- command registration;
- item registration;
- platform storage;
- networking registration;
- client rendering hooks;
- client screen registration;
- loader-specific APIs.

### Put public docs in `docs`

Use `docs` for public documentation, examples, release notes, and API guidance.

Do not put private notes, local workflow files, build artifacts, logs, test worlds, or generated jars in `docs`.

## Design rule

The repository should stay easy to port.

Core logic should not depend directly on Fabric or NeoForge APIs. Loader-specific classes should adapt loader events, storage, networking, and client hooks into common systems.