# Developer Overview

This page explains how **World Remembers: Living Legends** is organized from a developer point of view.

## What the mod does

Living Legends listens to important world events, turns them into world memory data, scores that activity, clusters it into meaningful locations, and promotes suitable candidates into saved `NamedPlace` records.

Saved places can then be surfaced through:

- `/places` commands;
- World Journal GUI;
- title overlay when entering a saved place;
- lore-style chat notifications when a new place is created.

## High-level data flow

    Server events
      -> WorldMemoryEvent / chunk stats
      -> ScoreEngine
      -> PlaceClusterer
      -> NamedPlaceCreator
      -> WorldMemoryStorageData
      -> Commands / Journal / Title overlay / Notifications

## Loader split

The project is designed around shared logic and loader-specific glue.

| Area | Responsibility |
| --- | --- |
| `common` | Shared models, scoring, naming, validation, config model, compat core |
| `fabric` | Fabric entrypoints, commands, events, storage, networking, client hooks |
| `neoforge` | NeoForge entrypoint, item registration, SavedData, commands, events, networking, client hooks |

The goal is to keep game logic in shared code and keep loader APIs isolated in their own modules.

## Main runtime systems

### World memory

World memory is the server-side system that stores activity, saved places, deleted markers, discovery data, journal discovery state, decay state, and schema version information.

The main data container is `WorldMemoryStorageData`.

### Place generation

Place generation collects world activity, scores it, clusters it, and creates or updates named places.

Important classes include:

- `WorldMemoryEvent`
- `ScoreEngine`
- `PlaceClusterer`
- `NamedPlaceCreator`
- `NamedPlace`
- `PlaceType`
- `PlaceCause`

### Name generation

Generated names are not stored as plain translated strings. The mod uses `NameRecipe` so clients can resolve generated names in their own language.

Manual names are stored as literal names.

Runtime names, such as pet names or named mob names, are preserved as literal tokens.

### World Journal

The World Journal is the player-facing GUI for browsing remembered places.

The GUI must remain payload-backed. Client screens should request data from the server and should not read server storage directly.

### Title overlay

The title overlay is a client display shown when a player enters a saved named place.

The server decides when a player enters a place. The client only displays the resolved title.

### Compat registries

Compat registries are data-driven mappings used to add themes for modded content.

Supported registry categories:

- boss themes;
- structure themes;
- biome themes;
- mob themes;
- block themes;
- dimension themes.

Simple compat should usually be added through JSON data, not hardcoded Java logic.

## Contributor expectations

Good changes should:

- keep server logic authoritative;
- keep client GUI code payload-backed, not storage-backed;
- preserve existing saved worlds unless a migration is included;
- keep optional integrations optional;
- pass build, selftest, validate, and relevant runtime checks;
- avoid broad refactors inside focused bug fixes or compat changes.

## Common change types

### Data compat

Adds JSON entries for modded bosses, structures, biomes, mobs, blocks, or dimensions.

This is usually the safest type of extension because it does not require a direct mod dependency.

### Code/API compat

Adds optional integration with another mod API, such as a map mod or claims mod.

These integrations must not become required dependencies. If the other mod is not installed, Living Legends must still load normally.

### Loader port

Adds or updates a loader module.

Loader ports should be done in stages:

1. storage;
2. commands;
3. events;
4. networking;
5. client UI;
6. journal item;
7. compat reload;
8. runtime tests.

### Core behavior change

Changes scoring, clustering, naming, decay, storage, permissions, or journal behavior.

These changes need extra care because they can affect existing worlds.

## Areas that need extra caution

Avoid changing these systems casually:

- storage schema;
- NBT keys;
- `worldStateVersion` semantics;
- `NameRecipe` format;
- networking payload shape;
- permission rules for rename, delete, restore, and teleport;
- title overlay trigger semantics;
- journal server-client architecture;
- compat registry paths;
- deleted marker suppression behavior.

## Recommended validation before submitting changes

At minimum, run:

    ./gradlew build

Then test in-game when the change touches runtime behavior.

Useful commands:

    /places debug selftest
    /places debug validate
    /places debug config validate

For compat changes, also use:

    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>