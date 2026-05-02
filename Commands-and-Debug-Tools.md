# Commands and Debug Tools

This page documents the `/places` command tree and debug tools in **World Remembers: Living Legends**.

Commands are important for development, testing, server administration, compatibility work, and release validation.

## Core rule

Commands must operate on server-side world memory.

Client UI state should not be treated as authoritative.

All management and debug actions should validate permissions on the server.

## Command groups

The `/places` command tree has four main groups:

| Group | Purpose |
| --- | --- |
| Player commands | View nearby and saved places |
| Admin commands | Create, rename, delete, regenerate, export, import, reload |
| Deleted marker commands | Inspect and clear deleted-place suppression markers |
| Debug commands | Validate, selftest, inspect internals, test naming, test compat, test title overlay |

## Player commands

These commands are useful for normal players and basic testing.

    /places list
    /places nearest
    /places info <id|nearest|here>

## `/places list`

Lists saved named places.

Expected use:

    /places list

Use this to confirm that saved places exist and that candidates are not being shown as final places.

## `/places nearest`

Shows the nearest saved named place.

Expected use:

    /places nearest

Useful for checking place radius, center position, and nearby place detection.

## `/places info <id|nearest|here>`

Shows detailed information about a place.

Expected use:

    /places info nearest
    /places info here
    /places info <place_id>

Use this when inspecting:

- place type;
- center;
- radius;
- dimension;
- score;
- cause;
- generated or manual name;
- source chunks;
- bounds;
- debug metadata.

## Admin commands

Admin commands modify world memory or reload data.

    /places create <type> <radius> <name>
    /places rename <id|nearest|here> <new_name>
    /places delete <id|nearest|here>
    /places regenerate <id|nearest|here> [force]
    /places regenerate all [force]
    /places export
    /places import
    /places reload

These commands should require appropriate permission.

## `/places create <type> <radius> <name>`

Creates a custom named place at the command source position.

Expected use:

    /places create general_landmark 48 Test Place
    /places create battlefield 64 Old Battlefield

Use this for:

- quick title overlay testing;
- journal testing;
- manual place behavior;
- persistence checks;
- permission checks.

After creating a place, test:

    /places list
    /places nearest
    /places info nearest
    /places debug title

## `/places rename <id|nearest|here> <new_name>`

Renames a saved place with a manual literal name.

Expected use:

    /places rename nearest New Name
    /places rename here The Old Crossing
    /places rename <place_id> Custom Place Name

Important behavior:

- manual names should display literally;
- manual names should not be translated;
- manual names should survive place updates;
- generated `NameRecipe` data should not be destroyed unnecessarily.

After rename, test:

    /places info nearest
    /places debug validate

Also check the World Journal and title overlay.

## `/places delete <id|nearest|here>`

Deletes a saved place.

Expected use:

    /places delete nearest
    /places delete here
    /places delete <place_id>

Expected behavior:

- deleted place disappears from normal listings;
- deleted marker suppression is created or preserved when appropriate;
- the same old activity should not immediately recreate the place if suppression is enabled.

After delete, test:

    /places list
    /places deleted list
    /places debug validate
    /places debug repair dryrun

## `/places regenerate <id|nearest|here> [force]`

Regenerates one saved place.

Expected use:

    /places regenerate nearest
    /places regenerate here
    /places regenerate <place_id>
    /places regenerate nearest force

Use with care.

Regeneration can affect generated naming and derived data.

Manual names should not be unexpectedly lost unless the command behavior explicitly forces it.

## `/places regenerate all [force]`

Regenerates all saved places.

Expected use:

    /places regenerate all
    /places regenerate all force

Use this mainly for development worlds and controlled testing.

Before using it on important worlds, back up the world.

## `/places export`

Exports place data.

Expected use:

    /places export

Use export for:

- backups;
- diagnostics;
- migration testing;
- comparing behavior between builds;
- reporting issues.

## `/places import`

Imports place data.

Expected use:

    /places import

Use import for:

- restoring exported data;
- migration testing;
- duplicate detection testing;
- cross-world testing.

Importing into the same world may skip entries as duplicates. That can be expected behavior.

## `/places reload`

Reloads Living Legends configuration and data-driven content where supported.

Expected use:

    /places reload

Use this after:

- changing config;
- changing datapack compat JSON;
- changing name data if reload-supported;
- testing invalid config handling.

After reload, run:

    /places debug config validate
    /places debug compat summary
    /places debug validate

## Deleted marker commands

Deleted markers suppress automatic recreation of deleted places.

Commands:

    /places deleted list
    /places deleted clear <markerId>
    /places deleted clear all

## `/places deleted list`

Lists deleted-place suppression markers.

Expected use:

    /places deleted list

Use this after deleting a place to confirm suppression marker behavior.

## `/places deleted clear <markerId>`

Clears one deleted marker.

Expected use:

    /places deleted clear <marker_id>

After clearing a marker, old activity may be able to create a similar place again.

## `/places deleted clear all`

Clears all deleted markers.

Expected use:

    /places deleted clear all

Use with care.

If old chunk activity still exists, previously deleted places may be recreated. This can be expected behavior.

## Debug commands

Debug commands are developer and administrator tools.

    /places debug selftest
    /places debug validate
    /places debug repair dryrun
    /places debug config validate
    /places debug chunk
    /places debug nearby
    /places debug farm
    /places debug namebatch
    /places debug namecause
    /places debug nameaudit
    /places debug decay
    /places debug spacing
    /places debug title
    /places debug compat
    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>

## `/places debug selftest`

Runs internal self-tests.

Expected use:

    /places debug selftest

Use after:

- major logic changes;
- loader ports;
- storage changes;
- compat registry changes;
- release builds.

A release candidate should pass selftest on a clean world.

## `/places debug validate`

Validates stored world memory data.

Expected use:

    /places debug validate

Use this after:

- place creation;
- rename;
- delete;
- restore;
- import;
- migration;
- storage changes;
- restarting the world.

Validation should detect issues such as:

- broken place ids;
- invalid positions;
- invalid bounds;
- stale journal refs;
- invalid name recipes;
- deleted marker problems;
- inconsistent storage data.

Do not hide validator warnings without fixing the underlying issue or adding a proper migration.

## `/places debug repair dryrun`

Inspects possible storage repairs without mutating data.

Expected use:

    /places debug repair dryrun

Important rule:

    dryrun must not modify world memory

Use this for:

- diagnosing old development worlds;
- checking stale journal refs;
- seeing what repair would do before allowing any real repair action;
- release QA.

## `/places debug config validate`

Validates the loaded config.

Expected use:

    /places debug config validate

Use after:

- editing config;
- running `/places reload`;
- testing invalid values;
- changing config defaults;
- changing config parser code.

Bad config values should not crash the server when safe fallback behavior is possible.

## `/places debug chunk`

Inspects chunk memory data around the command source.

Expected use:

    /places debug chunk

Use this to debug:

- raw activity accumulation;
- event counters;
- chunk stats;
- candidate activity;
- why a place did or did not generate nearby.

## `/places debug nearby`

Inspects nearby place and candidate information.

Expected use:

    /places debug nearby

Use this to debug:

- radius checks;
- title overlay detection;
- nearby journal behavior;
- overlapping places;
- nearest place selection.

## `/places debug farm`

Inspects anti-farm or activity-spam behavior.

Expected use:

    /places debug farm

Use this when debugging:

- repeated mob kills;
- passive mob killing;
- combat spam;
- farm-heavy chunks;
- activity that should not generate too many places.

## `/places debug namebatch`

Runs batch name generation checks.

Expected use:

    /places debug namebatch

Use after changing:

- name patterns;
- name tokens;
- translations;
- style pools;
- name generation logic.

Check that generated names are varied, readable, and valid.

## `/places debug namecause`

Inspects name generation by cause.

Expected use:

    /places debug namecause

Use this to debug how place cause data affects naming.

Important for:

- boss sites;
- first discoveries;
- pet memorials;
- named mob memorials;
- dimension discoveries;
- biome-themed names.

## `/places debug nameaudit`

Audits name data quality.

Expected use:

    /places debug nameaudit

Use this to find issues such as:

- missing translations;
- invalid token forms;
- broken pattern references;
- weak pattern coverage;
- invalid runtime memorial patterns.

## `/places debug decay`

Inspects candidate decay behavior.

Expected use:

    /places debug decay

Use this when checking:

- old unpromoted activity;
- candidate score reduction;
- decay timing;
- whether saved places are unaffected.

Important rule:

    decay should not reduce existing NamedPlace score, name, radius, or source chunks

## `/places debug spacing`

Inspects place spacing rules.

Expected use:

    /places debug spacing

Use this for:

- `GENERAL_LANDMARK` spacing;
- duplicate prevention;
- same-type minimum distance;
- distance from any named place;
- merge or suppression behavior.

General landmarks should remain sparse and should not block more important place types.

## `/places debug title`

Tests or inspects title overlay behavior.

Expected use:

    /places debug title

Use this to verify:

- server-to-client title payload;
- client overlay rendering;
- manual name display;
- generated `NameRecipe` display;
- saved-place entry detection;
- clear behavior.

The title overlay should show saved `NamedPlace` records only, not candidates.

## Compat debug commands

Compat commands inspect data-driven registry entries.

    /places debug compat
    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>

Use these after adding or editing compat JSON.

## `/places debug compat`

Shows general compat debug information.

Expected use:

    /places debug compat

Use this for a quick compat system check.

## `/places debug compat summary`

Shows loaded compat registry summary.

Expected use:

    /places debug compat summary

Use this after:

- `/reload`;
- adding datapack compat;
- adding built-in compat resources;
- checking Fabric and NeoForge resource parity.

## Compat lookup commands

Lookup exact ids in compat registries.

Examples:

    /places debug compat lookup boss minecraft:wither
    /places debug compat lookup structure minecraft:stronghold
    /places debug compat lookup biome minecraft:plains
    /places debug compat lookup mob minecraft:creeper
    /places debug compat lookup block minecraft:diamond_ore
    /places debug compat lookup dimension minecraft:the_nether

Modded examples:

    /places debug compat lookup boss cataclysm:ender_guardian
    /places debug compat lookup structure twilightforest:lich_tower
    /places debug compat lookup biome regions_unexplored:redwoods
    /places debug compat lookup block examplemod:mythril_ore
    /places debug compat lookup dimension aether:the_aether

If a lookup fails, check:

- datapack path;
- JSON syntax;
- exact namespaced id;
- registry folder name;
- whether `/reload` was run;
- whether the built jar contains the JSON file;
- server log warnings.

## Recommended development workflows

## New feature workflow

After implementing a feature:

    ./gradlew clean build

Then in-game:

    /places debug selftest
    /places debug validate
    /places debug config validate

If the feature touches compat:

    /places debug compat summary

If the feature touches title overlay:

    /places debug title

If the feature touches name generation:

    /places debug namebatch
    /places debug nameaudit

## Storage change workflow

After storage changes:

1. Create a fresh world.
2. Create at least one place.
3. Rename it.
4. Delete it.
5. Restart the world.
6. Confirm persistence.
7. Run validation.

Commands:

    /places debug selftest
    /places debug validate
    /places debug repair dryrun

## Naming change workflow

After name data changes:

    /places debug namebatch
    /places debug namecause
    /places debug nameaudit
    /places debug validate

Also test:

- World Journal display;
- title overlay display;
- manual names;
- pet memorial runtime names;
- named mob memorial runtime names;
- English client language;
- Russian client language.

## Compat change workflow

After compat JSON changes:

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

Then trigger the relevant gameplay event.

## Title overlay workflow

To test title overlay:

1. Create or find a saved place.
2. Move away from the place.
3. Move back into the place.
4. Confirm the overlay appears.
5. Test manual name display.
6. Test generated name display.
7. Run debug title command.

Commands:

    /places create general_landmark 48 Test Title Place
    /places debug title
    /places info nearest

## Journal workflow

To test World Journal behavior:

1. Create or generate a place.
2. Open the World Journal item.
3. Confirm the place appears.
4. Rename the place.
5. Delete the place.
6. Restore or verify deleted marker behavior.
7. Restart the world.
8. Open the journal again.

Useful commands:

    /places list
    /places info nearest
    /places debug validate
    /places debug repair dryrun

## Release validation workflow

Before preparing a release build, run:

    ./gradlew clean build

Then test in-game:

    /places debug selftest
    /places debug validate
    /places debug config validate
    /places debug compat summary

Also test:

- World Journal item opens;
- title overlay appears;
- place creation works;
- rename works;
- delete works;
- persistence after restart works;
- dedicated server starts;
- Fabric and NeoForge behavior match where applicable.

## Permission testing

Test commands and journal actions as:

| Player type | What to test |
| --- | --- |
| Singleplayer owner | Rename/delete should work according to config |
| Operator | Admin and debug commands should work |
| Non-operator multiplayer player | Restricted actions should be denied |
| Dedicated server console | Admin diagnostics should work where supported |

Do not rely on client-side button visibility as permission enforcement.

The server must check permissions.

## Command output guidelines

Good command output should be:

- clear;
- short enough to read in chat;
- useful for debugging;
- stable enough for issue reports;
- explicit about errors;
- explicit when no data exists;
- careful with long ids and long place names.

For very large data, prefer summary output and targeted lookup commands.

## Adding a new command

When adding a new command:

1. Decide whether it is player, admin, deleted-marker, or debug.
2. Add server-side permission checks.
3. Keep core logic in shared code where possible.
4. Add Fabric command wiring.
5. Add NeoForge command wiring.
6. Add useful success and error messages.
7. Add translations if needed.
8. Test in singleplayer.
9. Test on dedicated server.
10. Test as operator and non-operator.
11. Update this wiki page if the command is public or useful for developers.

## Adding a new debug command

A good debug command should:

- inspect one clear system;
- avoid mutating data unless clearly documented;
- be safe on dedicated servers;
- show enough information to diagnose issues;
- not spam huge output by default;
- include exact ids when relevant;
- work on both Fabric and NeoForge if the underlying feature exists on both.

Debug commands are part of the developer workflow, so keep them reliable.

## Common mistakes

### Showing candidates as saved places

Commands should distinguish internal candidates from saved `NamedPlace` records.

### Mutating data in dry run

`repair dryrun` must not modify world memory.

### Forgetting permissions

Admin and debug commands should not be available to normal players unless explicitly intended.

### Updating one loader only

Command registration must remain equivalent between Fabric and NeoForge.

### Weak error messages

A command should explain why it failed when possible.

Examples:

- place not found;
- no nearby place;
- missing permission;
- invalid type;
- invalid id;
- compat entry not found;
- config invalid.

### Using command fixes to hide storage bugs

If validation reports broken data, fix the storage or migration logic.

Do not simply suppress the warning.

## Safe command rule

A command change is safe when:

1. it runs on the server;
2. it validates permissions;
3. it works on dedicated servers;
4. Fabric and NeoForge behavior are equivalent;
5. it does not bypass storage validation;
6. it does not mutate data from dry-run paths;
7. it gives clear output;
8. relevant debug and validation commands still pass.