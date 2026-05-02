# Release Checklist

This page describes the release checklist for **World Remembers: Living Legends**.

Use this checklist before publishing a new release build for Fabric, NeoForge, or any future supported loader.

## Core rule

Release artifacts should be clean, reproducible, and public-ready.

Do not include local build folders, logs, test worlds, temporary datapacks, private notes, or development-only files in public release packages.

## Current release targets

| Target | Value |
| --- | --- |
| Minecraft | `1.21.1` |
| Java | `21` |
| Fabric | Supported |
| NeoForge | Supported |
| Mod id | `living_legends` |
| Current release version | `1.0.0` |
| License | MIT |

## Release artifact names

Expected release jars:

    living_legends-fabric-1.0.0.jar
    living_legends-neoforge-1.0.0.jar

Do not publish development jars, broken builds, test jars, or old artifacts by mistake.

## Pre-release checklist

Before preparing artifacts, check:

1. Version numbers are correct.
2. Changelog is updated.
3. README is updated.
4. License is included.
5. Fabric build passes.
6. NeoForge build passes.
7. Dedicated server startup works for supported loaders.
8. World Journal works.
9. Title overlay works.
10. Commands work.
11. Storage persists after restart.
12. Compat registry loads.
13. Selftest passes.
14. Validate passes.
15. Config validation passes.
16. No temporary development files are included.

## Version checklist

Check version values in:

    gradle.properties
    fabric/src/main/resources/fabric.mod.json
    neoforge/src/main/resources/META-INF/neoforge.mods.toml
    README.md
    CHANGELOG.md
    release notes

Expected current version:

    1.0.0

Also check that jar file names use the same version.

## Clean build

Run a clean build before preparing release artifacts.

Linux or macOS:

    ./gradlew clean build

Windows:

    .\gradlew.bat clean build

Expected result:

- build passes;
- Fabric jar is created;
- NeoForge jar is created;
- no compile errors;
- no missing resource errors.

## Build only Fabric

Linux or macOS:

    ./gradlew :fabric:build

Windows:

    .\gradlew.bat :fabric:build

Expected output:

    fabric/build/libs/living_legends-fabric-1.0.0.jar

## Build only NeoForge

Linux or macOS:

    ./gradlew :neoforge:build

Windows:

    .\gradlew.bat :neoforge:build

Expected output:

    neoforge/build/libs/living_legends-neoforge-1.0.0.jar

## Runtime validation commands

Run these in a fresh test world:

    /places debug selftest
    /places debug validate
    /places debug config validate
    /places debug compat summary

Expected result:

- selftest passes;
- validate has no unexpected warnings;
- config validate passes;
- compat summary shows loaded registries.

## Fabric runtime checklist

Test the Fabric jar with:

- Minecraft `1.21.1`;
- Fabric Loader compatible with the project;
- Fabric API compatible with the project.

Checklist:

1. Client starts.
2. World loads.
3. World Journal item exists.
4. World Journal opens.
5. `/places debug selftest` passes.
6. `/places debug validate` passes.
7. `/places debug config validate` passes.
8. `/places debug compat summary` works.
9. A named place can be created or generated.
10. Title overlay appears for a saved place.
11. Rename works.
12. Delete works.
13. Restart world.
14. Data persists.

## NeoForge runtime checklist

Test the NeoForge jar with:

- Minecraft `1.21.1`;
- NeoForge `21.1.x`.

Checklist:

1. Client starts.
2. World loads.
3. World Journal item exists.
4. World Journal opens.
5. `/places debug selftest` passes.
6. `/places debug validate` passes.
7. `/places debug config validate` passes.
8. `/places debug compat summary` works.
9. A named place can be created or generated.
10. Title overlay appears for a saved place.
11. Rename works.
12. Delete works.
13. Restart world.
14. Data persists.

## Dedicated server checklist

For each supported loader:

1. Start a dedicated server.
2. Confirm there is no client-only class crash.
3. Join with a matching client.
4. Run `/places debug selftest`.
5. Run `/places debug validate`.
6. Open the World Journal item.
7. Create or generate a named place.
8. Confirm title overlay works on the client.
9. Restart server.
10. Confirm data persists.

Dedicated server safety is required for release.

## World Journal release checks

Test:

1. Open journal in a world with no places.
2. Open journal in a world with multiple places.
3. Places tab works.
4. Nearby tab works.
5. Settings tab works.
6. Search works.
7. Sort works.
8. Filter works.
9. Generated names display correctly.
10. Manual names display literally.
11. Long titles wrap correctly.
12. Long descriptions wrap correctly.
13. Rename works with permission.
14. Delete works with permission.
15. Teleport works only with permission.
16. Non-operator restrictions work in multiplayer.

## Title overlay release checks

Test:

1. Create or find a saved place.
2. Move away from it.
3. Move back into it.
4. Title overlay appears.
5. Generated name displays correctly.
6. Manual name displays literally.
7. Pet or named mob runtime names display literally.
8. Debug title command works.
9. Overlay clears or fades correctly.
10. Dedicated server networking works.

Useful command:

    /places debug title

## Named place generation release checks

Test at least:

| Case | Expected result |
| --- | --- |
| Player death | `DEATH_SITE` |
| Hostile combat | `BATTLEFIELD` |
| Passive mob killing | `SLAUGHTER_FIELD` |
| Boss kill | `BOSS_SITE` |
| Named tamed pet death | `PET_MEMORIAL` |
| Named non-pet mob death | `NAMED_MOB_MEMORIAL` |
| Valuable block discovery | `FIRST_DISCOVERY` when configured |
| Structure discovery | `FIRST_DISCOVERY` when detected |
| General activity | Sparse `GENERAL_LANDMARK` |

Important checks:

- candidates are not shown as saved places;
- deleted markers suppress recreation;
- manual names survive updates;
- general landmarks do not spam the world.

## Storage release checks

Test:

1. Create a place.
2. Rename it.
3. Delete it.
4. Check deleted marker behavior.
5. Restart world.
6. Confirm persistence.
7. Run validate.
8. Run repair dryrun.
9. Export data.
10. Import data in a suitable test scenario.

Commands:

    /places create general_landmark 48 Release Storage Test
    /places rename nearest Release Storage Test Renamed
    /places delete nearest
    /places deleted list
    /places debug validate
    /places debug repair dryrun
    /places export
    /places import

Important rule:

    /places debug repair dryrun

must not mutate world data.

## Compat release checks

Check built-in compat data in both loader jars.

Required folders:

    boss_themes
    structure_themes
    biome_themes
    mob_themes
    block_themes
    dimension_themes

Required path inside resources:

    data/living_legends/world_remembers/

Commands:

    /places debug compat summary
    /places debug compat lookup boss minecraft:wither
    /places debug compat lookup structure minecraft:stronghold
    /places debug compat lookup biome minecraft:plains
    /places debug compat lookup mob minecraft:creeper
    /places debug compat lookup block minecraft:diamond_ore
    /places debug compat lookup dimension minecraft:the_nether

Expected result:

- registries load;
- lookup commands work;
- missing optional mod ids do not crash the server.

## Translation release checks

Check at least:

- `en_us`;
- `ru_ru`.

Test:

1. Main item name.
2. World Journal UI labels.
3. Place type names.
4. Command messages.
5. Error messages.
6. Title overlay text.
7. Generated name display.
8. Manual name display.
9. Pet and named mob runtime names.
10. Long Russian strings in the journal.

Important rules:

- manual names are literal;
- runtime pet and named mob names are literal;
- generated names resolve through `NameRecipe`.

## Config release checks

Test:

1. Default config is generated or loaded.
2. `/places debug config validate` passes.
3. `/places reload` works.
4. Invalid numeric values fall back safely when possible.
5. Invalid enum values fall back safely when possible.
6. Server does not crash on recoverable config problems.
7. Important config toggles affect gameplay as expected.

Commands:

    /places reload
    /places debug config validate

## Permissions release checks

Test as:

| Player type | Expected result |
| --- | --- |
| Singleplayer owner | Can manage places according to default rules |
| Operator | Can use admin and debug actions |
| Non-operator multiplayer player | Restricted actions are denied |
| Dedicated server console | Admin diagnostics work where supported |

Actions to check:

- list;
- info;
- rename;
- delete;
- restore;
- teleport;
- debug commands;
- journal buttons.

Server-side permission checks are required.

Client-side button visibility is not enough.

## Public source package checklist

A public source package may include:

    common/
    fabric/
    neoforge/
    docs/
    .github/
    gradle/
    gradlew
    gradlew.bat
    build.gradle
    settings.gradle
    gradle.properties
    README.md
    CHANGELOG.md
    CONTRIBUTING.md
    LICENSE
    COMPAT_API.md
    PORTING_NOTES.md

A public source package should not include:

    build/
    .gradle/
    out/
    run/
    logs/
    crash-reports/
    generated jars
    generated zips
    test worlds
    temporary datapacks
    local launcher folders
    private notes
    scratch files
    local machine paths
    IDE files with private paths

## Jar inspection checklist

Before publishing jars, check that the jars contain:

- mod metadata;
- icon;
- language files;
- item model;
- textures;
- recipes;
- compat JSON;
- no temporary test resources;
- no private notes;
- no source-only internal files.

Expected metadata:

Fabric:

    fabric.mod.json

NeoForge:

    META-INF/neoforge.mods.toml

Expected resource paths:

    assets/living_legends/
    data/living_legends/

## Release notes checklist

Release notes should include:

- version;
- supported Minecraft version;
- supported loaders;
- important features;
- bug fixes;
- known issues, if any;
- installation notes;
- compatibility notes;
- links to source and issue tracker.

Avoid including:

- internal development notes;
- local paths;
- private workflow details;
- temporary testing notes;
- raw logs unless specifically useful for a technical release note.

## GitHub Release checklist

Before creating a GitHub Release:

1. Confirm release version.
2. Confirm jars are final.
3. Confirm release notes are ready.
4. Upload Fabric jar.
5. Upload NeoForge jar.
6. Upload source archive if desired.
7. Check download file names.
8. Check that old or incorrect artifacts are not attached.
9. Mark as pre-release only if it is not final.
10. Publish when ready.

Recommended attached files:

    living_legends-fabric-1.0.0.jar
    living_legends-neoforge-1.0.0.jar

Optional:

    world-remembers-living-legends-1.0.0-github-source-clean.zip

## Mod platform checklist

When publishing to a mod platform, check:

- project title;
- short summary;
- description;
- Minecraft version;
- loader tag;
- Java requirement;
- license;
- dependencies;
- optional dependencies;
- screenshots if used;
- changelog;
- correct jar for the selected loader.

Important:

- Fabric page should receive the Fabric jar.
- NeoForge page should receive the NeoForge jar.
- Do not upload both loader jars to the wrong loader category.

## Dependency checklist

Fabric:

- Fabric Loader compatible with project target;
- Fabric API compatible with project target.

NeoForge:

- NeoForge compatible with project target.

Do not list optional integrations as required dependencies unless they are truly required.

## Final artifact folder checklist

A local `dist` or release folder should contain only final public artifacts.

Good contents:

    living_legends-fabric-1.0.0.jar
    living_legends-neoforge-1.0.0.jar
    world-remembers-living-legends-1.0.0-github-source-clean.zip

Bad contents:

    old jars
    old zips
    logs
    crash reports
    test worlds
    build folders
    private notes
    temporary datapacks
    unfinished artifacts

## Common release mistakes

### Uploading the wrong loader jar

Always check the jar name and target loader before uploading.

### Publishing old artifacts

Clear old local release files before preparing new artifacts.

### Forgetting dedicated server

A client-only test is not enough for release.

### Missing compat JSON from one loader

Check both Fabric and NeoForge jars.

### Leaving temporary test datapacks in resources

Temporary datapacks should not be part of release jars.

### Breaking old worlds without migration

Storage changes must be migration-safe or clearly documented as breaking changes.

### Publishing source with private files

Public source packages should be clean and project-only.

### Forgetting translations

Check at least English and Russian UI paths.

## Release acceptance rule

A release is ready when:

1. clean build passes;
2. Fabric artifact is tested;
3. NeoForge artifact is tested;
4. dedicated server startup is safe;
5. World Journal works;
6. title overlay works;
7. storage persists;
8. selftest passes;
9. validate passes;
10. config validate passes;
11. compat summary works;
12. artifacts are clean;
13. release notes are ready.