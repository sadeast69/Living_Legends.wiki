# Loader Porting Guide

This page explains how to port **World Remembers: Living Legends** between Minecraft loaders.

The current project structure supports shared logic in `common` and loader-specific implementations in `fabric` and `neoforge`.

## Core rule

Keep gameplay logic in `common`.

Keep loader APIs in loader modules.

A loader port should adapt platform-specific events, storage, commands, networking, item registration, and client hooks to the shared systems.

## Current loader modules

| Module | Purpose |
| --- | --- |
| `common` | Shared logic, models, scoring, naming, validation, compat core |
| `fabric` | Fabric implementation |
| `neoforge` | NeoForge implementation |

## What belongs in `common`

Use `common` for logic that should behave the same on every loader.

Examples:

- `NamedPlace`;
- `WorldMemoryStorageData`;
- `WorldMemoryEvent`;
- `ScoreEngine`;
- `PlaceClusterer`;
- `NamedPlaceCreator`;
- `NameRecipe`;
- `NameGenerator`;
- `LivingLegendsConfig`;
- `WorldMemoryDataValidator`;
- compat registry models;
- shared utility logic.

Do not put Fabric or NeoForge imports in `common`.

## What belongs in loader modules

Use loader modules for platform-specific glue.

Examples:

- mod entrypoint;
- item registration;
- command registration;
- event hooks;
- persistent world storage;
- NBT read/write bridge if needed;
- networking registration;
- client screen registration;
- client rendering hooks;
- resource reload listeners;
- optional loader-specific integrations.

## Recommended porting order

A loader port should be done in stages.

Recommended order:

1. Create loader module structure.
2. Add loader metadata.
3. Add entrypoint.
4. Add item registration.
5. Add storage.
6. Add commands.
7. Add server events.
8. Add networking.
9. Add World Journal item behavior.
10. Add client journal GUI.
11. Add title overlay.
12. Add compat registry reload.
13. Add translations, models, textures, and recipes.
14. Build.
15. Runtime smoke test.
16. Validate and selftest.

Do not try to port everything at once.

## Stage 1: module structure

Create a loader module beside existing modules.

Example:

    common/
    fabric/
    neoforge/
    newloader/

The new module should have:

    newloader/build.gradle
    newloader/src/main/java/
    newloader/src/main/resources/

Update:

    settings.gradle

to include the module.

## Stage 2: metadata

Add loader metadata in the new module resources.

Examples:

Fabric:

    fabric/src/main/resources/fabric.mod.json

NeoForge:

    neoforge/src/main/resources/META-INF/neoforge.mods.toml

The metadata should define:

- mod id: `living_legends`;
- mod name;
- version;
- Minecraft version;
- Java requirement;
- loader dependency;
- optional dependencies if needed;
- entrypoint class.

## Stage 3: entrypoint

Create the loader entrypoint.

The entrypoint should:

- initialize config;
- register items;
- register events;
- register commands;
- register networking;
- register compat reload;
- avoid client-only classes on dedicated server.

Fabric example responsibilities:

    ModInitializer
    ClientModInitializer

NeoForge example responsibilities:

    @Mod
    event bus registration
    client-only setup through client event paths

## Stage 4: item registration

Register the World Journal item.

Item id:

    living_legends:world_journal

Expected behavior:

- max stack size 1;
- opens the World Journal;
- appears in the appropriate creative tab;
- works on client and server;
- does not store world memory in the item stack.

The item should be registered through the loader's item registration system.

## Stage 5: storage

Storage is one of the most important porting stages.

The shared model is:

    WorldMemoryStorageData

The loader module must provide persistence for it.

Fabric uses persistent state.

NeoForge uses `SavedData`.

A new loader port needs an equivalent world-level storage service.

The storage service should support:

- load world memory;
- create world memory if missing;
- mark dirty after changes;
- save on world/server save;
- expose access to server-side systems;
- avoid client-only imports.

## Storage id

Use the same logical storage id where possible:

    world_remembers_living_legends_world_memory

Keeping this stable helps with consistency and migration.

## Stage 6: NBT or data serialization

If the loader needs custom serialization, implement it carefully.

The port must preserve the logical data schema used by:

    WorldMemoryStorageData

Important data:

- versions;
- chunk stats;
- named places;
- name recipes;
- place causes;
- place bounds;
- place stats;
- first discoveries;
- first world events;
- first player events;
- event counters;
- deleted markers;
- journal discovery refs;
- candidate decay state.

Do not change NBT keys or schema shape unless the change is intentional and migrated.

## Stage 7: commands

Register `/places` commands on the new loader.

Commands should expose the same behavior as existing loaders.

Important commands:

    /places list
    /places nearest
    /places info <id|nearest|here>
    /places create <type> <radius> <name>
    /places rename <id|nearest|here> <new_name>
    /places delete <id|nearest|here>
    /places regenerate <id|nearest|here> [force]
    /places regenerate all [force]
    /places export
    /places import
    /places reload
    /places deleted list
    /places deleted clear <markerId>
    /places deleted clear all

Debug commands:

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

Do not change command behavior only on one loader unless the difference is documented.

## Stage 8: server events

Hook gameplay events into common world memory logic.

Important event categories:

- player death;
- mob death;
- boss kill;
- pet death;
- named mob death;
- block mining;
- valuable block discovery;
- structure discovery;
- dimension travel;
- portal usage;
- respawn point activity;
- visit sampling;
- block placement intent if supported;
- server tick or player tick for title checks.

Each event hook should convert loader-specific data into shared world memory operations.

## Pet and named mob detection

Be careful with pet and named mob detection.

Expected behavior:

- named tamed or owned pet death becomes `PET_MEMORIAL`;
- named non-pet mob death becomes `NAMED_MOB_MEMORIAL`;
- pet branch has priority over generic named mob branch;
- runtime names are preserved literally.

This is an important parity check for any loader port.

## Stage 9: networking

Implement payloads for:

- place title overlay;
- World Journal C2S;
- World Journal S2C.

Main payloads:

| Payload | Direction | Purpose |
| --- | --- | --- |
| `PlaceTitleS2CPayload` | Server to client | Show or clear title overlay |
| `WorldJournalC2SPayload` | Client to server | Journal requests and actions |
| `WorldJournalS2CPayload` | Server to client | Journal pages, status, and errors |

The server must validate all client requests.

The client must not read world memory directly.

## Stage 10: World Journal service

Port or connect the server-side World Journal service.

The service should:

- read server storage;
- build journal responses;
- filter and sort places;
- validate permissions;
- process rename;
- process delete;
- process restore;
- process teleport;
- send updated response data.

Actions must be server-authoritative.

## Stage 11: World Journal GUI

Port the client GUI.

The GUI should:

- open from the journal item;
- show Places, Nearby, and Settings;
- handle long names;
- handle long descriptions;
- support search, filters, sorting, and pagination;
- show generated names resolved from `NameRecipe`;
- show manual names literally;
- send actions to the server;
- handle server error responses gracefully.

The GUI should not directly access server storage.

## Stage 12: title overlay

Port title overlay rendering.

Expected behavior:

- server detects entry into saved `NamedPlace`;
- server sends title payload;
- client resolves name;
- client renders overlay;
- candidates do not trigger overlay;
- saved places only;
- clear payload works;
- debug title command works.

Client-only rendering code must stay client-only.

## Stage 13: compat registry reload

Implement reload support for compat JSON.

Required registry folders:

    boss_themes
    structure_themes
    biome_themes
    mob_themes
    block_themes
    dimension_themes

Required resource path:

    data/living_legends/world_remembers/

For built-in compat, make sure the new loader jar includes the same built-in compat JSON files.

Debug commands must work:

    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>

## Stage 14: resources

Copy or port required resources:

    assets/living_legends/lang/
    assets/living_legends/models/
    assets/living_legends/textures/
    data/living_legends/recipe/
    data/living_legends/world_remembers/

At minimum, check:

- `en_us` translations;
- `ru_ru` translations;
- world journal item model;
- world journal texture;
- GUI textures;
- recipes;
- compat registry JSON.

## Stage 15: config

The shared config model lives in `common`.

The loader module should:

- load config on server start;
- validate config;
- support reload if the command exists;
- not crash on bad config values when fallback is possible.

Useful commands:

    /places reload
    /places debug config validate

## Stage 16: build

Run a clean build.

For all modules:

    ./gradlew clean build

For only the new loader module:

    ./gradlew :newloader:build

On Windows:

    .\gradlew.bat clean build
    .\gradlew.bat :newloader:build

Fix compile errors before moving to runtime tests.

## Stage 17: runtime smoke test

Test in a clean world.

Minimum smoke test:

1. Launch client.
2. Create a new world.
3. Confirm the mod loads.
4. Confirm the World Journal item exists.
5. Use the journal item.
6. Run `/places debug selftest`.
7. Run `/places debug validate`.
8. Create or trigger a named place.
9. Enter the place and confirm the title overlay.
10. Open journal and confirm the place appears.
11. Rename the place if allowed.
12. Delete and restore the place if allowed.
13. Restart the world.
14. Confirm persistence.

## Dedicated server test

A loader port is not complete until dedicated server startup is safe.

Test:

1. Start a dedicated server with the ported jar.
2. Join with a matching client.
3. Run selftest.
4. Run validate.
5. Trigger a named place.
6. Test journal networking.
7. Test title overlay networking.
8. Stop and restart server.
9. Confirm data persists.

Dedicated server must not crash because of client-only imports.

## Client-only safety

Client-only classes must stay out of server paths.

Avoid importing:

- screens;
- renderers;
- Minecraft client classes;
- client-only networking helpers;

from:

- common logic;
- storage;
- server events;
- command handlers;
- server networking.

For NeoForge, client-only code should stay under the client package.

For Fabric, client-only code should stay in client initializer and client classes.

## Parity checklist

A loader port should match existing loader behavior.

Check:

| Feature | Expected |
| --- | --- |
| Build | Passes |
| Dedicated server startup | Passes |
| Client startup | Passes |
| Config load | Works |
| `/places` commands | Work |
| Selftest | Passes |
| Validate | Passes |
| Storage persistence | Works |
| Player death site | Works |
| Battlefield generation | Works |
| Boss site | Works |
| Pet memorial | Works |
| Named mob memorial | Works |
| First discovery | Works |
| General landmark spacing | Works |
| Deleted markers | Work |
| Journal item | Works |
| Journal GUI | Works |
| Rename/delete/restore | Work |
| Teleport permission | Works |
| Title overlay | Works |
| Compat reload | Works |
| Built-in compat JSON | Present |
| Translations | Present |

## Storage parity checklist

Test these on the new loader:

1. Create place.
2. Rename place.
3. Delete place.
4. Restore place.
5. Create first discovery.
6. Create pet memorial.
7. Create named mob memorial.
8. Restart world.
9. Confirm all data persists.
10. Run `/places debug validate`.

If a saved world behaves differently on different loaders, inspect NBT read/write parity.

## Event parity checklist

Test these event categories:

1. Player death.
2. Hostile mob combat.
3. Passive mob killing.
4. Boss kill.
5. Named tamed pet death.
6. Named non-pet mob death.
7. Valuable block mining.
8. Structure discovery.
9. Dimension entry.
10. Portal use.
11. General activity sampling.

## Journal parity checklist

Test:

1. Open journal with item.
2. Empty world journal.
3. Journal with multiple places.
4. Search.
5. Sort.
6. Filter.
7. Nearby tab.
8. Settings tab.
9. Long generated name.
10. Long manual name.
11. Rename.
12. Delete.
13. Restore.
14. Teleport with permission.
15. Teleport without permission.
16. Multiplayer non-operator behavior.

## Title overlay parity checklist

Test:

1. Enter saved place.
2. Leave place.
3. Re-enter after cooldown.
4. Manual name display.
5. Generated name display.
6. Runtime pet name display.
7. Runtime named mob name display.
8. Debug title command.
9. Clear behavior.
10. Client language display.

## Compat parity checklist

Test:

1. Built-in compat JSON loaded.
2. Datapack compat JSON loaded.
3. `/reload` reloads compat data.
4. Boss lookup works.
5. Structure lookup works.
6. Biome lookup works.
7. Mob lookup works.
8. Block lookup works.
9. Dimension lookup works.
10. Missing optional mod ids do not crash.

## Common porting mistakes

### Putting loader APIs in `common`

Do not import Fabric, NeoForge, or loader-specific APIs in shared logic.

### Updating only build files

A port is not just a build file.

It needs storage, commands, events, networking, client hooks, resources, and runtime tests.

### Forgetting storage persistence

A mod that works until restart is not fully ported.

Test reload persistence.

### Forgetting dedicated server

Client-only imports can pass client testing and still crash dedicated servers.

Always test server startup.

### Porting GUI before networking

The journal GUI should be backed by server payloads.

Networking and service logic must exist before the GUI is considered complete.

### Trusting client actions

Rename, delete, restore, and teleport must be validated server-side.

### Forgetting built-in compat JSON

If built-in compat JSON is missing from one loader jar, compat lookups will differ.

### Breaking `NameRecipe`

Generated names must remain localizable.

Do not replace recipes with plain strings.

### Changing schema without migration

Existing worlds can break.

Add safe read and migration behavior when saved data changes.

## Optional integrations during ports

Optional integrations should stay optional.

For example, a map mod integration should not make the map mod a required dependency unless that is the explicit design.

Recommended pattern:

    common interface
      -> no-op implementation
      -> Fabric optional implementation
      -> NeoForge optional implementation

Core logic should call an abstraction, not directly load optional mod classes.

## Backporting to older Minecraft versions

Backports are harder than loader ports because Minecraft APIs may differ.

When backporting:

1. Check Java version.
2. Check mappings and package changes.
3. Check registry APIs.
4. Check NBT APIs.
5. Check networking APIs.
6. Check item and creative tab APIs.
7. Check command APIs.
8. Check event availability.
9. Check client GUI APIs.
10. Check resource/data pack version.

Backports may require compatibility shims or separate branches.

## Forward-porting to newer Minecraft versions

Forward ports usually need checks for:

- registry changes;
- data component changes;
- networking changes;
- item API changes;
- GUI/rendering changes;
- command registration changes;
- NBT or codec changes;
- loader API changes.

Do not assume a newer Minecraft version is a drop-in upgrade.

## Minimum acceptance checklist

A loader port can be considered minimally accepted when:

1. The loader jar builds.
2. Client starts.
3. Dedicated server starts.
4. World Journal item exists.
5. Journal GUI opens.
6. `/places debug selftest` passes.
7. `/places debug validate` passes.
8. At least one named place can be created.
9. Title overlay appears for a saved place.
10. Data persists after restart.
11. Built-in compat summary works.
12. No client-only crash on server.

## Recommended final validation

Run:

    ./gradlew clean build

Then in-game:

    /places debug selftest
    /places debug validate
    /places debug config validate
    /places debug compat summary

Then test:

- journal item;
- title overlay;
- rename;
- delete;
- restore;
- persistence after restart;
- dedicated server startup.

## Safe porting rule

A loader port is safe when loader-specific code adapts platform APIs to shared systems without changing shared behavior unnecessarily.

If behavior differs between loaders, document it or fix the parity gap.