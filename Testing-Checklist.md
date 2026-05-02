# Testing Checklist

This page provides testing checklists for **World Remembers: Living Legends**.

Use this page before submitting changes, preparing releases, testing loader ports, adding compat data, or touching core systems such as storage, naming, networking, the World Journal, or title overlays.

## Core rule

A change is not done when it only compiles.

A good change should also be tested in-game when it affects runtime behavior.

## Minimum validation

For most code changes, run:

    ./gradlew clean build

Then test in-game:

    /places debug selftest
    /places debug validate
    /places debug config validate

For compat changes, also run:

    /places debug compat summary

For title overlay changes, also run:

    /places debug title

## Build checklist

Use this checklist for any code change.

| Check | Expected result |
| --- | --- |
| Clean build | Passes |
| Fabric build | Passes if Fabric is affected |
| NeoForge build | Passes if NeoForge is affected |
| No generated build files committed | Build artifacts stay out of source |
| No temporary test resources included | Temporary datapacks and logs stay out of release resources |
| No client-only imports in server paths | Dedicated server remains safe |

Commands:

    ./gradlew clean build
    ./gradlew :fabric:build
    ./gradlew :neoforge:build

On Windows:

    .\gradlew.bat clean build
    .\gradlew.bat :fabric:build
    .\gradlew.bat :neoforge:build

## Fresh world smoke test

Use this for major changes, release candidates, and loader ports.

1. Launch the game.
2. Create a new world.
3. Confirm the game loads without errors.
4. Confirm the World Journal item exists.
5. Run `/places debug selftest`.
6. Run `/places debug validate`.
7. Run `/places debug config validate`.
8. Create or trigger a named place.
9. Confirm `/places list` shows the place.
10. Confirm `/places nearest` finds it nearby.
11. Confirm `/places info nearest` works.
12. Enter the place and confirm the title overlay appears.
13. Open the World Journal and confirm the place is listed.
14. Rename the place.
15. Delete the place.
16. Check deleted markers.
17. Restart the world.
18. Confirm data persists.

Useful commands:

    /places debug selftest
    /places debug validate
    /places debug config validate
    /places list
    /places nearest
    /places info nearest
    /places debug title
    /places deleted list

## Dedicated server smoke test

Use this for loader ports, networking changes, storage changes, and release builds.

1. Start a dedicated server.
2. Confirm the server starts without client-only crashes.
3. Join with a matching client.
4. Run `/places debug selftest`.
5. Run `/places debug validate`.
6. Open the World Journal item.
7. Create or trigger a named place.
8. Confirm the title overlay appears on the client.
9. Rename a place if permission allows it.
10. Delete a place if permission allows it.
11. Restart the server.
12. Confirm saved data persists.

Expected result:

- no client-only class crash;
- networking works;
- journal works;
- title overlay works;
- storage persists.

## Fabric checklist

Use this when touching Fabric code or shared behavior that should affect Fabric.

1. Build Fabric jar.
2. Launch Fabric client.
3. Launch or test Fabric server if relevant.
4. Confirm World Journal item exists.
5. Open the World Journal.
6. Trigger or create a named place.
7. Confirm title overlay.
8. Run selftest.
9. Run validate.
10. Check compat summary if compat changed.
11. Restart world and confirm persistence.

Commands:

    ./gradlew :fabric:build
    /places debug selftest
    /places debug validate
    /places debug compat summary

## NeoForge checklist

Use this when touching NeoForge code or shared behavior that should affect NeoForge.

1. Build NeoForge jar.
2. Launch NeoForge client.
3. Launch or test NeoForge server if relevant.
4. Confirm World Journal item exists.
5. Open the World Journal.
6. Trigger or create a named place.
7. Confirm title overlay.
8. Run selftest.
9. Run validate.
10. Check compat summary if compat changed.
11. Restart world and confirm persistence.

Commands:

    ./gradlew :neoforge:build
    /places debug selftest
    /places debug validate
    /places debug compat summary

## Named place generation checklist

Use this when changing scoring, clustering, event hooks, place creation, deleted markers, or place type behavior.

Test these cases:

| Case | Expected result |
| --- | --- |
| Player death | Creates or updates `DEATH_SITE` |
| Hostile combat | Creates or updates `BATTLEFIELD` |
| Passive mob killing | Creates or updates `SLAUGHTER_FIELD` |
| Boss kill | Creates or updates `BOSS_SITE` |
| Named tamed pet death | Creates `PET_MEMORIAL` |
| Named non-pet mob death | Creates `NAMED_MOB_MEMORIAL` |
| Valuable block discovery | Creates `FIRST_DISCOVERY` when configured |
| Structure discovery | Creates `FIRST_DISCOVERY` when detected |
| Dimension entry | Creates dimension discovery or threshold place when configured |
| General activity | Creates sparse `GENERAL_LANDMARK` only when appropriate |

Important checks:

- candidates are not shown as final places;
- `GENERAL_LANDMARK` does not spam the map;
- deleted places are not instantly recreated;
- higher-priority places are not blocked by generic landmarks;
- manual names survive updates.

Useful commands:

    /places list
    /places nearest
    /places info nearest
    /places debug chunk
    /places debug nearby
    /places debug spacing
    /places debug decay
    /places debug validate

## Pet and named mob memorial checklist

Use this when changing entity death hooks, cause detection, name generation, or loader event code.

1. Name a tamed pet.
2. Kill or let the pet die.
3. Confirm the place type is `PET_MEMORIAL`.
4. Confirm the pet name is preserved.
5. Confirm the pet name is displayed literally.
6. Confirm the pet was not classified as `NAMED_MOB_MEMORIAL`.
7. Name a non-pet mob.
8. Kill the named non-pet mob.
9. Confirm the place type is `NAMED_MOB_MEMORIAL`.
10. Confirm the named mob name is preserved.
11. Run validation.

Useful commands:

    /places list
    /places info nearest
    /places debug validate
    /places debug nameaudit

## Title overlay checklist

Use this when changing title overlay logic, networking, name display, movement checks, or client rendering.

1. Create or find a saved place.
2. Move outside the place radius.
3. Move back into the place.
4. Confirm the title overlay appears.
5. Confirm it shows only saved places, not candidates.
6. Rename the place manually.
7. Re-enter the place.
8. Confirm the manual name displays literally.
9. Test a generated name.
10. Confirm `NameRecipe` display works.
11. Test pet or named mob memorial title if relevant.
12. Confirm clear/fade behavior works.
13. Run debug title command.
14. Test on dedicated server if networking changed.

Useful commands:

    /places create general_landmark 48 Test Title Place
    /places debug title
    /places info nearest

## World Journal checklist

Use this when changing GUI, networking, permissions, journal service, storage refs, or name display.

1. Open the World Journal item.
2. Open it in a world with no places.
3. Open it in a world with several places.
4. Switch between Places, Nearby, and Settings.
5. Search places.
6. Sort places.
7. Filter places.
8. Select a place.
9. Confirm generated names display correctly.
10. Confirm manual names display literally.
11. Confirm pet and named mob names display literally.
12. Rename a place.
13. Delete a place.
14. Restore or verify deleted marker behavior.
15. Test teleport with permission.
16. Test teleport without permission.
17. Test long names.
18. Test long descriptions.
19. Restart world and confirm persistence.
20. Run validation.

Useful commands:

    /places list
    /places info nearest
    /places debug validate
    /places debug repair dryrun

## Storage checklist

Use this when changing `WorldMemoryStorageData`, NBT serialization, schema versions, migrations, export/import, deleted markers, journal refs, or persistence.

1. Create a fresh world.
2. Create a named place.
3. Rename the place.
4. Delete the place.
5. Check deleted marker behavior.
6. Restart the world.
7. Confirm the place data persists as expected.
8. Create a first discovery place.
9. Create or test a pet memorial.
10. Create or test a named mob memorial.
11. Export data.
12. Import data into a suitable test world.
13. Run validate.
14. Run repair dryrun.
15. Test Fabric persistence if Fabric storage changed.
16. Test NeoForge persistence if NeoForge storage changed.

Useful commands:

    /places create general_landmark 48 Storage Test
    /places rename nearest Storage Test Renamed
    /places delete nearest
    /places deleted list
    /places export
    /places import
    /places debug validate
    /places debug repair dryrun

Important rules:

- `repair dryrun` must not mutate data;
- old worlds should load when migration support is expected;
- stale journal refs should not be created for missing active places;
- `NameRecipe` should not be replaced with plain text storage.

## Name generation checklist

Use this when changing name patterns, tokens, translations, `NameRecipe`, name style selection, runtime literal handling, or place cause naming.

1. Generate a death site name.
2. Generate a battlefield name.
3. Generate a boss site name.
4. Generate a first discovery name.
5. Generate a pet memorial name with a custom pet name.
6. Generate a named mob memorial name with a custom mob name.
7. Rename a place manually.
8. Confirm manual name is literal.
9. Confirm runtime pet or mob names are literal.
10. Confirm existing places are not renamed unexpectedly.
11. Test English display.
12. Test Russian display.
13. Check title overlay display.
14. Check World Journal display.
15. Run name debug commands.
16. Run validation.

Useful commands:

    /places debug namebatch
    /places debug namecause
    /places debug nameaudit
    /places debug validate

Important rules:

- generated names use `NameRecipe`;
- manual names stay literal;
- runtime pet and mob names stay literal;
- existing places should not rename themselves because name pools changed.

## Compat checklist

Use this when adding or changing compat JSON.

1. Check JSON syntax.
2. Check folder path.
3. Check exact namespaced ids.
4. Load world or run `/reload`.
5. Run compat summary.
6. Run exact lookup commands.
7. Trigger relevant gameplay event if the target mod is installed.
8. Confirm the generated place uses expected context.
9. Confirm unresolved optional mod ids do not crash the server.
10. Test Fabric if built-in Fabric resources changed.
11. Test NeoForge if built-in NeoForge resources changed.
12. Run selftest.
13. Run validate.

Useful commands:

    /reload
    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>
    /places debug selftest
    /places debug validate

Required folders:

    boss_themes
    structure_themes
    biome_themes
    mob_themes
    block_themes
    dimension_themes

## Config checklist

Use this when changing config defaults, config parsing, config validation, or reload behavior.

1. Start a fresh world with default config.
2. Run config validation.
3. Edit a safe config value.
4. Run `/places reload`.
5. Run config validation again.
6. Test invalid number fallback.
7. Test invalid enum fallback.
8. Confirm server does not crash when fallback is possible.
9. Confirm changed values affect gameplay where expected.
10. Confirm old config files still load when compatibility is expected.

Useful commands:

    /places reload
    /places debug config validate
    /places debug validate

## Networking checklist

Use this when changing title payloads, journal payloads, client handlers, server handlers, or payload registration.

1. Start client and server.
2. Join world.
3. Open World Journal item.
4. Request a page.
5. Rename a place.
6. Delete a place.
7. Restore or refresh.
8. Test teleport with permission.
9. Test teleport without permission.
10. Trigger title overlay.
11. Test debug title command.
12. Confirm errors do not crash GUI.
13. Confirm generated names display from `NameRecipe`.
14. Confirm manual names display literally.
15. Test dedicated server startup.
16. Test both loaders if shared payload logic changed.

Useful commands:

    /places debug title
    /places debug validate

## Permission checklist

Use this when changing commands, journal actions, teleport, or permission logic.

Test as:

| User type | Expected checks |
| --- | --- |
| Singleplayer owner | Can manage places according to default rules |
| Operator | Can use admin/debug actions |
| Non-operator multiplayer player | Restricted actions are denied |
| Dedicated server console | Admin diagnostics work where supported |

Actions to test:

- list;
- info;
- rename;
- delete;
- restore;
- teleport;
- debug commands;
- journal buttons.

Important rule:

    Client-side button visibility is not permission enforcement.

The server must validate permissions.

## Release candidate checklist

Use this before publishing a release candidate.

1. Clean build passes.
2. Fabric jar builds.
3. NeoForge jar builds.
4. Fabric client launches.
5. NeoForge client launches.
6. Dedicated server starts for supported loaders.
7. World Journal opens.
8. Title overlay works.
9. Place creation works.
10. Rename works.
11. Delete works.
12. Persistence works after restart.
13. Selftest passes.
14. Validate passes.
15. Config validate passes.
16. Compat summary works.
17. Built-in compat JSON is present in release jars.
18. No temporary test datapacks are included.
19. No logs, test worlds, generated zips, or build folders are included in source package.
20. README, changelog, and release notes are up to date.

Commands:

    ./gradlew clean build
    /places debug selftest
    /places debug validate
    /places debug config validate
    /places debug compat summary

## Regression checklist

Use this after fixing a bug.

1. Reproduce the bug on the old build if possible.
2. Apply or test the fix.
3. Confirm the bug no longer happens.
4. Test the closest related system.
5. Test at least one unrelated core flow.
6. Run selftest.
7. Run validate.
8. Restart world if persistence was involved.
9. Test both loaders if the bug was in shared code.

Examples:

| Bug area | Related systems to retest |
| --- | --- |
| Journal GUI | Networking, permissions, long text, storage refs |
| Title overlay | Networking, name resolution, movement checks |
| Storage | Persistence, validation, repair dryrun |
| Name generation | NameRecipe, translations, manual names |
| Compat | Reload, lookup, gameplay trigger |
| Entity death | Pet memorials, named mob memorials, cause metadata |

## Issue reproduction checklist

When investigating a reported issue, collect:

- Minecraft version;
- loader and loader version;
- Living Legends version;
- installed mods;
- whether it happens in singleplayer or multiplayer;
- latest log;
- crash report if any;
- steps to reproduce;
- expected result;
- actual result;
- screenshots for GUI issues;
- relevant `/places debug validate` output;
- relevant `/places debug compat summary` output for compat issues.

Try to reproduce with the smallest mod set possible.

## Common failure signs

| Symptom | Possible area |
| --- | --- |
| World Journal does not open | Networking, item use, client handler |
| Place appears in commands but not journal | Journal service, filters, stale refs |
| Title does not appear | Title detection, payload, client overlay |
| Place recreates after deletion | Deleted marker suppression |
| Pet becomes named mob memorial | Pet detection priority |
| Generated name shows fallback only | NameRecipe, translations, client resolution |
| Dedicated server crashes | Client-only import in server path |
| Compat lookup fails | JSON path, id spelling, reload, registry folder |
| Validate warns after normal actions | Storage, stale refs, migration, validator |
| Data disappears after restart | Storage dirty flag, NBT read/write, SavedData/persistent state |

## Safe acceptance rule

A change can be accepted when:

1. it builds;
2. affected runtime behavior was tested;
3. selftest passes;
4. validate passes;
5. dedicated server safety is preserved;
6. Fabric and NeoForge parity is preserved where relevant;
7. old worlds are not broken without a migration plan;
8. no temporary development files are included in public artifacts.