# Contribution Guidelines

This page explains how to contribute to **World Remembers: Living Legends**.

Living Legends is a multi-loader Minecraft mod with shared logic in `common` and loader-specific implementations in `fabric` and `neoforge`.

## Core rule

Keep changes focused.

A good contribution should solve one clear problem without changing unrelated systems.

## Project targets

| Target | Value |
| --- | --- |
| Minecraft | `1.21.1` |
| Java | `21` |
| Fabric | Supported |
| NeoForge | Supported |
| Mod id | `living_legends` |
| License | MIT |

## Before contributing

Before making changes, read:

- [[Developer Overview|Developer-Overview]]
- [[Project Structure|Project-Structure]]
- [[Building From Source|Building-From-Source]]
- [[Core Architecture|Core-Architecture]]
- [[Testing Checklist|Testing-Checklist]]

For compat work, also read:

- [[Compat Registry Guide|Compat-Registry-Guide]]

For loader work, also read:

- [[Loader Porting Guide|Loader-Porting-Guide]]

## Good contribution types

Useful contributions include:

- bug fixes;
- crash fixes;
- dedicated server safety fixes;
- Fabric and NeoForge parity fixes;
- translation improvements;
- documentation improvements;
- data-driven compat entries;
- naming pattern and token improvements;
- World Journal GUI fixes;
- title overlay fixes;
- storage validation improvements;
- safe performance improvements;
- optional integrations with other mods.

## Keep scope small

Good scope:

- fix one journal layout bug;
- add one compat JSON file;
- fix one storage validation issue;
- improve one group of translations;
- add one optional integration behind a safe loader check.

Risky scope:

- rewrite storage while fixing a GUI bug;
- change `NameRecipe` while adding translations;
- rebalance every place type while adding one compat entry;
- refactor both loader modules while fixing a command typo;
- change permissions while working on title overlay rendering.

If a change touches many systems, explain why.

## Systems that need extra caution

Do not change these casually:

- storage schema;
- NBT key names;
- `worldStateVersion` behavior;
- `NameRecipe` format;
- networking payload shape;
- journal server-client architecture;
- title overlay trigger logic;
- deleted marker suppression;
- candidate decay behavior;
- `GENERAL_LANDMARK` spacing;
- permissions for rename, delete, restore, and teleport;
- compat registry paths.

If a contribution touches any of these systems, it should include a clear explanation and testing notes.

## Repository layout

Main modules:

| Path | Purpose |
| --- | --- |
| `common/` | Shared gameplay logic |
| `fabric/` | Fabric implementation |
| `neoforge/` | NeoForge implementation |
| `docs/` | Public documentation |
| `.github/` | GitHub templates and metadata |

Put shared behavior in `common`.

Put loader-specific glue in `fabric` or `neoforge`.

Do not import Fabric or NeoForge APIs into `common`.

## Build requirements

You need:

- Java 21 or newer;
- Git;
- internet access for dependency downloads;
- the included Gradle wrapper.

Build everything:

    ./gradlew clean build

On Windows:

    .\gradlew.bat clean build

Build only Fabric:

    ./gradlew :fabric:build

Build only NeoForge:

    ./gradlew :neoforge:build

On Windows:

    .\gradlew.bat :fabric:build
    .\gradlew.bat :neoforge:build

## Testing requirements

At minimum, run:

    ./gradlew clean build

Then test in-game when the change affects runtime behavior.

Useful commands:

    /places debug selftest
    /places debug validate
    /places debug config validate

For compat changes:

    /places debug compat summary

For naming changes:

    /places debug namebatch
    /places debug nameaudit

For title overlay changes:

    /places debug title

See [[Testing Checklist|Testing-Checklist]] for detailed checks.

## Pull request expectations

A good pull request should include:

- a clear summary of the change;
- why the change is needed;
- what systems were touched;
- which loader or loaders were tested;
- build results;
- relevant in-game test results;
- screenshots for GUI changes;
- logs or crash reports for bug fixes when relevant.

If the change is small, the explanation can be short.

If the change touches storage, networking, naming, permissions, or loader parity, include more detail.

## Bug fix guidelines

For bug fixes, include:

- what was broken;
- how to reproduce it;
- what changed;
- how the fix was tested.

Good bug fix checklist:

1. Reproduce the issue if possible.
2. Fix the smallest relevant area.
3. Test the bug no longer happens.
4. Test related systems.
5. Run build.
6. Run selftest and validate.
7. Test both loaders if shared code changed.

## Feature guidelines

For new features, explain:

- what the feature does;
- whether it affects Fabric, NeoForge, or both;
- whether it changes saved data;
- whether it needs config;
- whether it needs translations;
- whether it affects multiplayer;
- whether it affects dedicated server safety.

New features should avoid breaking existing worlds.

If a feature requires storage changes, include migration or compatibility behavior.

## Data compat guidelines

Data compat is preferred when possible.

Use JSON compat for:

- boss themes;
- structure themes;
- biome themes;
- mob themes;
- block themes;
- dimension themes.

Required path:

    data/<namespace>/world_remembers/<registry_folder>/<file>.json

Supported registry folders:

    boss_themes
    structure_themes
    biome_themes
    mob_themes
    block_themes
    dimension_themes

After adding compat data, test:

    /reload
    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>

See [[Compat Registry Guide|Compat-Registry-Guide]] for details.

## Built-in compat guidelines

If compat data is added directly to Living Legends, add matching resources for supported loaders.

Fabric path:

    fabric/src/main/resources/data/living_legends/world_remembers/

NeoForge path:

    neoforge/src/main/resources/data/living_legends/world_remembers/

Check that both release jars include the data.

Do not add temporary test datapacks to release resources.

## Code/API compat guidelines

Use code/API compat only when JSON cannot express the integration.

Examples:

- map marker integration;
- claim mod integration;
- another mod's runtime event API;
- external mod API callbacks.

Optional integrations should stay optional.

Rules:

- do not make the target mod a required dependency unless intended;
- avoid direct class loading from `common`;
- use loader-specific integration bridges;
- use a no-op fallback when the target mod is missing;
- keep Living Legends working without the integration.

## Translation guidelines

The project supports at least:

- `en_us`;
- `ru_ru`.

Translation contributions are welcome.

When changing translations:

- keep placeholders intact;
- test long text in the World Journal;
- test title overlay readability;
- keep manual names literal;
- keep runtime pet and named mob names literal;
- do not translate literal player-provided names.

Generated names use `NameRecipe`, so translation changes can affect how new and existing generated names are displayed.

## Naming guidelines

Generated names should use `NameRecipe`.

Manual names should stay literal.

Runtime pet and named mob names should stay literal.

When adding or changing naming content:

1. Add or update patterns.
2. Add or update tokens.
3. Add required token forms.
4. Add `en_us` translations.
5. Add `ru_ru` translations.
6. Run naming debug commands.
7. Test World Journal display.
8. Test title overlay display.

Useful commands:

    /places debug namebatch
    /places debug namecause
    /places debug nameaudit
    /places debug validate

Do not change `NameRecipe` format without a migration plan.

## Storage guidelines

Storage changes are high risk.

Before changing storage, ask:

1. Does this affect existing worlds?
2. Does this need a schema version change?
3. Does this need a migration?
4. Does Fabric serialization need updating?
5. Does NeoForge serialization need updating?
6. Does export/import need updating?
7. Does validation need updating?

After storage changes, test:

    /places debug validate
    /places debug repair dryrun

Also test:

- create place;
- rename place;
- delete place;
- restart world;
- confirm persistence.

## Networking guidelines

Networking is used for:

- World Journal;
- title overlay.

Rules:

- the server is authoritative;
- client payloads are requests, not trusted actions;
- permission checks happen on the server;
- client GUI should not read storage directly;
- Fabric and NeoForge payload behavior should remain equivalent;
- dedicated server must not import client-only classes.

After networking changes, test:

- journal open;
- page request;
- rename;
- delete;
- restore or refresh;
- teleport permission;
- title overlay;
- error handling;
- dedicated server startup.

## World Journal guidelines

The World Journal must remain server-backed.

Client GUI should:

- request data from the server;
- display server-approved place entries;
- send actions to the server;
- handle errors safely;
- not read `WorldMemoryStorageData` directly.

Server code should:

- validate permissions;
- sanitize input;
- update storage;
- return updated data or errors.

Test:

- empty world;
- multiple places;
- long names;
- long descriptions;
- rename;
- delete;
- restore;
- teleport with permission;
- teleport without permission;
- persistence after restart.

## Title overlay guidelines

The title overlay should show saved `NamedPlace` records only.

The server decides when a player enters a place.

The client renders the payload.

Test:

- generated names;
- manual names;
- pet memorial names;
- named mob memorial names;
- enter and re-enter behavior;
- debug title command;
- dedicated server networking.

Useful command:

    /places debug title

## Permissions guidelines

Permissions are server-side.

Expected default behavior:

| Action | Expected access |
| --- | --- |
| View places | Normal players |
| Open journal | Normal players |
| Rename | Singleplayer owner or operator |
| Delete | Singleplayer owner or operator |
| Restore | Singleplayer owner or operator |
| Teleport | Operator or cheats |
| Debug commands | Operator/debug access |

Do not rely on client button visibility as permission enforcement.

## Dedicated server safety

Dedicated server safety is required.

Avoid client-only imports in:

- common logic;
- server events;
- storage;
- commands;
- server networking;
- config loading;
- compat reload.

Client-only code includes:

- screens;
- renderers;
- Minecraft client classes;
- client-only networking handlers;
- GUI-only state.

NeoForge client-only code should stay in the NeoForge client package.

Fabric client-only code should stay in Fabric client classes and client initializer paths.

## Performance guidelines

Living Legends watches world activity, so performance matters.

When changing runtime systems:

- avoid heavy work every tick;
- avoid scanning huge areas unnecessarily;
- avoid expensive operations inside frequent event hooks;
- cache where appropriate;
- keep debug-heavy logic behind debug commands;
- avoid sending huge network payloads;
- keep journal pages paginated;
- keep compat lookups efficient.

Performance changes should not weaken correctness.

## Documentation guidelines

Update documentation when changing:

- public commands;
- config options;
- compat JSON format;
- public API behavior;
- build requirements;
- loader support;
- release process;
- contribution process.

Public documentation should not include:

- local machine paths;
- private notes;
- temporary logs;
- generated build folders;
- internal scratch files;
- test worlds;
- private workflow notes.

## Files that should not be included

Do not include generated or private files in public source packages.

Avoid including:

- `build/`
- `.gradle/`
- `out/`
- `run/`
- `logs/`
- `crash-reports/`
- generated jars;
- generated zips;
- test worlds;
- temporary datapacks;
- local launcher folders;
- private IDE metadata with local paths;
- internal notes or scratch files.

## Code style guidelines

Keep code readable and boring.

Prefer:

- clear names;
- small methods;
- focused classes;
- explicit validation;
- server-side authority;
- simple data models;
- helpful error messages;
- comments for non-obvious behavior.

Avoid:

- broad unrelated refactors;
- hidden side effects;
- loader APIs in common code;
- client imports in server paths;
- changing storage format without migration;
- hardcoded compat when JSON would work;
- swallowing exceptions without diagnostics.

## Error handling guidelines

Good error handling should:

- fail safely;
- explain what went wrong;
- avoid crashing the server when fallback is possible;
- avoid corrupting storage;
- avoid hiding validation problems;
- help users report issues.

For config and data files, prefer:

- warnings for recoverable problems;
- fallback defaults when safe;
- clear validation output;
- no silent data loss.

## Issue report guidelines

A useful bug report should include:

- Minecraft version;
- loader and loader version;
- Living Legends version;
- whether it happens on Fabric, NeoForge, or both;
- singleplayer or multiplayer;
- installed mods;
- latest log;
- crash report if any;
- steps to reproduce;
- expected behavior;
- actual behavior;
- screenshots for GUI issues;
- relevant `/places debug validate` output;
- relevant `/places debug compat summary` output for compat issues.

## Pull request checklist

Before opening a pull request, check:

1. The change has a clear purpose.
2. Unrelated systems were not modified.
3. Build passes.
4. Runtime behavior was tested if relevant.
5. Selftest passes if relevant.
6. Validate passes if relevant.
7. Fabric was tested if affected.
8. NeoForge was tested if affected.
9. Dedicated server safety was considered.
10. Translations were updated if UI text changed.
11. Wiki or docs were updated if public behavior changed.
12. No generated or private files are included.

## Review checklist

Reviewers should check:

- Is the scope clear?
- Does it belong in `common`, `fabric`, or `neoforge`?
- Are server/client boundaries respected?
- Are permissions enforced server-side?
- Is storage compatibility preserved?
- Does it keep Fabric and NeoForge parity?
- Are optional integrations still optional?
- Are debug and validation tools still useful?
- Are tests or manual verification notes included?
- Does documentation need updating?

## Common contribution mistakes

### Changing too much at once

Large unrelated changes are difficult to review and test.

Keep contributions focused.

### Fixing only one loader

If shared behavior is affected, check both Fabric and NeoForge.

### Breaking dedicated server

Client-only imports can crash dedicated servers.

Always keep client code isolated.

### Bypassing server authority

The client should not directly modify world memory.

### Weakening validation

Do not silence validation warnings to hide a bug.

Fix the underlying issue.

### Replacing `NameRecipe` with plain text

Generated names should remain localizable.

### Ignoring deleted markers

Deleted marker suppression is important player control.

### Adding hard dependency compat accidentally

Optional integrations should not break the mod when the target mod is missing.

## Final acceptance rule

A contribution is ready when it is focused, builds successfully, preserves server authority, keeps loader parity where relevant, does not break existing worlds, and has been tested with the relevant in-game debug tools.