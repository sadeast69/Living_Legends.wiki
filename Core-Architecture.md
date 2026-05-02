# Core Architecture

This page describes the core architecture of **World Remembers: Living Legends**.

Living Legends is built around one main rule:

**The server owns world memory. The client only displays data sent by the server.**

This is important for multiplayer safety, persistence, permissions, and loader portability.

## Architecture overview

The mod is split into shared logic and loader-specific glue.

    common/
      Shared gameplay logic, models, scoring, naming, validation, compat registries

    fabric/
      Fabric entrypoints, events, storage, networking, commands, client hooks

    neoforge/
      NeoForge entrypoint, events, SavedData, networking, commands, client hooks

The general data flow is:

    Server events
      -> world memory activity
      -> scoring
      -> clustering
      -> place creation or update
      -> storage
      -> commands, journal, notifications, title overlay

## Main design goals

The architecture is designed to be:

- server-authoritative;
- multiplayer-safe;
- portable between Fabric and NeoForge;
- friendly to data-driven compatibility;
- safe for existing worlds;
- easy to debug with commands;
- careful with client-only code.

## Shared `common` layer

The `common` module contains the gameplay systems that should behave the same on every loader.

Important responsibilities:

- world memory data models;
- place types and causes;
- score calculation;
- activity clustering;
- name generation;
- name recipes;
- config model;
- validation;
- decay logic;
- anti-farm logic;
- compat registry core.

Important classes include:

| Class | Purpose |
| --- | --- |
| `WorldMemoryStorageData` | Main saved world memory container |
| `WorldMemoryEvent` | Captured world activity event |
| `ChunkMemoryStats` | Aggregated activity data for a chunk |
| `ScoreEngine` | Calculates scores and thresholds |
| `PlaceClusterer` | Groups activity into place candidates |
| `NamedPlaceCreator` | Creates or updates final named places |
| `NamedPlace` | Saved place model |
| `PlaceType` | Place category enum |
| `PlaceCause` | Cause metadata for generated places |
| `DeletedPlaceMarker` | Suppression marker for deleted places |
| `NameRecipe` | Language-aware generated name format |
| `NameGenerator` | Name generation system |
| `WorldMemoryDataValidator` | Validation and diagnostic logic |
| `WorldRemembersCompatRegistries` | Data-driven compat registry state |
| `WorldRemembersCompatApi` | Public compat API entry point |

## Loader-specific layers

Loader modules should adapt platform APIs into the common systems.

They should not duplicate core gameplay behavior unless platform differences require it.

### Fabric layer

The Fabric module handles:

- Fabric mod initialization;
- Fabric item registration;
- Fabric events;
- Fabric persistent state;
- Fabric networking;
- Fabric command registration;
- Fabric client hooks;
- Fabric resource reload for compat JSON.

### NeoForge layer

The NeoForge module handles:

- NeoForge `@Mod` initialization;
- DeferredRegister item registration;
- NeoForge events;
- NeoForge `SavedData`;
- Mojmap NBT serialization;
- NeoForge networking payloads;
- NeoForge command registration;
- NeoForge client hooks;
- NeoForge resource reload for compat JSON.

## Server authority

The server is responsible for:

- collecting world events;
- deciding whether activity becomes a named place;
- storing places;
- storing deleted markers;
- checking permissions;
- deciding when a player enters a saved place;
- sending journal data to clients;
- sending title overlay packets to clients;
- sending place-created notifications.

The client is responsible for:

- rendering GUI screens;
- rendering title overlays;
- resolving translated text for display;
- sending player actions to the server;
- showing server-approved data.

Clients should not directly modify world memory.

## Place generation pipeline

The place generation pipeline starts with world activity.

Examples:

- player death;
- mob kill activity;
- boss kill;
- pet death;
- named mob death;
- valuable block mining;
- structure discovery;
- dimension discovery;
- respawn point activity;
- general travel or activity.

The simplified pipeline is:

    World activity
      -> WorldMemoryEvent
      -> ChunkMemoryStats
      -> ScoreEngine
      -> PlaceCandidate
      -> PlaceClusterer
      -> PlaceCluster
      -> NamedPlaceCreator
      -> NamedPlace

## Saved places

A saved place is represented by `NamedPlace`.

A `NamedPlace` stores information such as:

- id;
- type;
- center position;
- radius;
- dimension;
- score;
- cause;
- generated name recipe or manual name;
- source chunks;
- timestamps;
- discovery data;
- deleted/restored state where applicable.

Saved places are the only places that should be shown to players as real named locations.

Candidates and raw activity should remain internal.

## Place types

The core place categories are represented by `PlaceType`.

Current major categories include:

| Type | Meaning |
| --- | --- |
| `DEATH_SITE` | Player death location |
| `BATTLEFIELD` | Area with significant combat activity |
| `SLAUGHTER_FIELD` | Area with heavy passive mob killing |
| `FIRST_DISCOVERY` | First discovery of important content |
| `BOSS_SITE` | Boss kill location |
| `PET_MEMORIAL` | Memorial for a named or owned pet |
| `NAMED_MOB_MEMORIAL` | Memorial for a named non-pet mob |
| `GENERAL_LANDMARK` | General landmark created from broader activity |

## Scoring

`ScoreEngine` evaluates world activity and decides whether it is meaningful enough to become a place candidate.

Scoring should stay in `common` so Fabric and NeoForge behave the same.

When changing scoring, check:

- thresholds;
- anti-farm behavior;
- per-type balancing;
- candidate decay;
- general landmark spacing;
- existing save compatibility.

## Clustering

`PlaceClusterer` groups nearby activity into clusters.

The goal is to avoid creating many tiny overlapping places from related events.

Clustering should preserve meaningful locations while preventing noisy output.

## Place creation and updates

`NamedPlaceCreator` promotes valid clusters into saved places or updates existing places.

This system should handle:

- duplicate prevention;
- merge/update distance;
- same-type spacing;
- priority between place types;
- deleted marker suppression;
- source chunk tracking;
- name creation;
- cause creation.

## Deleted markers

When a player deletes a place, the mod can create a `DeletedPlaceMarker`.

Deleted markers prevent the same activity from instantly recreating the same place.

This behavior is important for player control.

Do not remove or weaken deleted marker suppression without a clear migration or design reason.

## Candidate decay

Candidate decay reduces old unpromoted activity over time.

Decay should affect only candidate or activity data that has not become a saved `NamedPlace`.

Decay must not silently reduce or rename existing saved places.

## Name architecture

Generated names use `NameRecipe`.

This allows a place name to be resolved on the client in the player's language.

Important rules:

- generated names should use `NameRecipe`;
- manual names should stay literal;
- pet names and named mob names should be preserved as literal runtime tokens;
- existing places should not be renamed automatically when name pools change;
- `NameRecipe` format should not be changed casually.

## World Journal architecture

The World Journal is a client GUI backed by server payloads.

The client should request journal data from the server.

The server should respond with the data the player is allowed to see or modify.

The GUI should not read `WorldMemoryStorageData` directly.

This matters because:

- singleplayer and multiplayer should use the same logic;
- permissions stay server-side;
- clients cannot edit world memory directly;
- Fabric and NeoForge can share behavior.

## Title overlay architecture

The title overlay is also server-authoritative.

The server detects when a player enters a saved place.

The server sends a title payload to the client.

The client renders the overlay.

The overlay should show saved `NamedPlace` entries only, not candidates or raw activity.

## Notification architecture

Place-created notifications are sent when a new saved place is created.

They should respect config options such as:

- enabled or disabled;
- per-type notification settings;
- nearby-only mode;
- radius;
- coordinates;
- dimension;
- place type;
- rate limits.

Notifications should not fire for internal candidates.

## Storage architecture

World memory storage is loader-specific at the persistence layer but shared at the data model layer.

Shared data:

    WorldMemoryStorageData

Fabric persistence:

    WorldRemembersPersistentState
    WorldRemembersLivingLegendsFabricStorage

NeoForge persistence:

    WorldRemembersNeoForgeSavedData
    WorldRemembersLivingLegendsNeoForgeStorage
    WorldRemembersLivingLegendsNeoForgeNbt

The goal is for both loaders to serialize and deserialize the same logical data.

## Schema versioning

Stored world data uses schema versioning.

Important class:

    WorldRemembersDataVersions

When changing saved data format:

1. Add a versioned migration.
2. Keep old worlds loadable.
3. Update validation.
4. Test with old and new data.
5. Do not reuse old keys for different meanings.

## Compat registry architecture

Compat registries are data-driven.

They allow modded content to contribute themes without hardcoded dependencies.

Supported categories:

- boss themes;
- structure themes;
- biome themes;
- mob themes;
- block themes;
- dimension themes.

Built-in data is stored under:

    data/living_legends/world_remembers/

This same logical path should stay consistent across loaders.

## Config architecture

The shared config model is in:

    common/src/main/java/com/worldremembers/livinglegends/config/

Important classes:

| Class | Purpose |
| --- | --- |
| `LivingLegendsConfig` | Main config model |
| `LivingLegendsConfigManager` | Loading and validation |
| `LivingLegendsConfigLoadResult` | Load result |
| `ConfigCommentWriter` | Human-readable comments |
| `SimpleJson` | Lightweight JSON support |

Config parsing should be safe. Bad values should not crash the server when a fallback is possible.

## Permission model

Permissions must be checked on the server.

Important behavior:

| Action | Expected permission logic |
| --- | --- |
| View places | Available to normal players |
| Open journal | Available to normal players |
| Rename place | Singleplayer owner or operator by default |
| Delete place | Singleplayer owner or operator by default |
| Restore place | Singleplayer owner or operator by default |
| Teleport | Operator or cheats by default |
| Debug commands | Operator/debug access |

Do not move permission checks into client-only code.

## Client-only safety

Client-only Minecraft classes must not leak into dedicated server paths.

Keep client code isolated in:

    fabric client entrypoint and client classes
    neoforge client package

NeoForge client-only code should stay under:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/client/

Dedicated server code must not import screens, renderers, or other client-only classes.

## Optional integrations

Optional integrations must remain optional.

For code/API compatibility with another mod:

- do not require the other mod as a hard dependency unless absolutely necessary;
- avoid direct class loading from common code;
- use loader-specific integration bridges;
- use a no-op fallback when the other mod is missing;
- keep the core mod loadable without the integration target.

## Debug philosophy

The mod includes debug commands because world memory systems can be hard to inspect manually.

Useful commands include:

    /places debug selftest
    /places debug validate
    /places debug repair dryrun
    /places debug config validate
    /places debug compat summary

When changing core behavior, these commands should remain reliable.

## What not to change casually

Avoid casual changes to:

- storage schema;
- NBT keys;
- `worldStateVersion` semantics;
- `NameRecipe` format;
- journal payload architecture;
- title overlay trigger logic;
- permission checks;
- compat registry paths;
- deleted marker suppression;
- candidate decay semantics;
- `GENERAL_LANDMARK` spacing rules.

## Good architecture rule

When adding new behavior, ask:

1. Is this shared game logic?
2. Is this loader glue?
3. Is this client-only rendering?
4. Is this server-side authority?
5. Does this affect saved worlds?
6. Does this need a migration?
7. Does this need Fabric and NeoForge parity?

If the answer is unclear, keep the change small and isolated.