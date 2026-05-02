# Storage and Data Schema

This page explains how **World Remembers: Living Legends** stores world memory data.

Storage is one of the most sensitive systems in the mod because it affects existing worlds. Changes to saved data should be made carefully and should include compatibility checks or migrations when needed.

## Core rule

`WorldMemoryStorageData` is the shared logical storage model.

Fabric and NeoForge use different platform persistence APIs, but they should store the same logical data.

## Main storage classes

| Class | Purpose |
| --- | --- |
| `WorldMemoryStorageData` | Shared world memory data container |
| `WorldRemembersDataVersions` | Current schema and sub-schema versions |
| `WorldRemembersPersistentState` | Fabric persistent state wrapper |
| `WorldRemembersLivingLegendsFabricNbt` | Fabric NBT read/write logic |
| `WorldRemembersLivingLegendsFabricStorage` | Fabric storage service |
| `WorldRemembersNeoForgeSavedData` | NeoForge `SavedData` wrapper |
| `WorldRemembersLivingLegendsNeoForgeNbt` | NeoForge NBT read/write logic |
| `WorldRemembersLivingLegendsNeoForgeStorage` | NeoForge storage service |
| `WorldMemoryDataValidator` | Validation and diagnostics |

## Current data versions

Current versions are defined in `WorldRemembersDataVersions`.

| Version key | Current value |
| --- | --- |
| `worldStateVersion` | `13` |
| `namedPlaceVersion` | `1` |
| `nameRecipeVersion` | `1` |
| `chunkMemoryVersion` | `1` |
| `deletedMarkerVersion` | `1` |
| `firstEventVersion` | `1` |
| `journalVersion` | `1` |
| `candidateDecayVersion` | `1` |
| `exportVersion` | `1` |

Do not change version numbers casually.

If saved data shape changes, update the relevant version and add compatible read or migration behavior.

## Loader storage

### Fabric

Fabric uses Minecraft persistent state.

Main classes:

    WorldRemembersPersistentState
    WorldRemembersLivingLegendsFabricNbt
    WorldRemembersLivingLegendsFabricStorage

The Fabric state id is:

    world_remembers_living_legends_world_memory

### NeoForge

NeoForge uses `SavedData`.

Main classes:

    WorldRemembersNeoForgeSavedData
    WorldRemembersLivingLegendsNeoForgeNbt
    WorldRemembersLivingLegendsNeoForgeStorage

The NeoForge state id is:

    world_remembers_living_legends_world_memory

Both loaders should preserve the same logical storage structure.

## Top-level storage fields

The main saved data contains:

| Field | Meaning |
| --- | --- |
| `schemaVersion` | Legacy or compatibility schema version |
| `worldStateVersion` | Current world state schema version |
| `namedPlaceVersion` | Named place sub-schema version |
| `nameRecipeVersion` | Name recipe sub-schema version |
| `chunkMemoryVersion` | Chunk memory sub-schema version |
| `journalVersion` | Journal/discovery sub-schema version |
| `candidateDecayVersion` | Candidate decay sub-schema version |
| `chunkStats` | Stored chunk activity |
| `namedPlaces` | Saved player-facing named places |
| `firstDiscoveries` | First discovery records |
| `firstWorldEvents` | First global world events |
| `firstPlayerWorldEvents` | First per-player world events |
| `eventCounters` | Global event counters |
| `deletedPlaceMarkers` | Deleted-place suppression markers |
| `playerDiscoveredPlaces` | Journal discovery refs by player |

## `WorldMemoryStorageData`

`WorldMemoryStorageData` is the shared in-memory data model.

It stores:

| Data | Purpose |
| --- | --- |
| `schemaVersion` | Loaded schema version |
| `chunkStatsByKey` | Chunk activity stats indexed by dimension/chunk |
| `namedPlaces` | Final saved named places |
| `firstDiscoveries` | First discovery records |
| `firstWorldEvents` | Global first-event tracking |
| `firstPlayerWorldEvents` | Player-specific first-event tracking |
| `eventCounters` | Global event counters |
| `deletedPlaceMarkers` | Deleted place suppression markers |
| `discoveredPlaceIdsByPlayer` | Journal discovery state |

The class provides synchronized methods for reading and updating data.

## Chunk stats

Chunk stats are stored as `ChunkMemoryStats`.

Important fields:

| Field | Meaning |
| --- | --- |
| `dimensionId` | Dimension id |
| `chunkX` | Chunk X coordinate |
| `chunkZ` | Chunk Z coordinate |
| `eventCount` | Total events in the chunk |
| `visitCount` | Visit events |
| `deathCount` | Death events |
| `combatEventCount` | Combat events |
| `buildEventCount` | Build-related events |
| `totalImportance` | Accumulated importance |
| `lastEventGameTime` | Last event game time |
| `minY` | Minimum Y seen in activity |
| `maxY` | Maximum Y seen in activity |
| `eventTypeCounts` | Per-event-type counters |
| `deathSiteEnvironmentCounts` | Death environment counters |
| `metadataCounts` | Metadata counters |
| `candidateDecayStates` | Per-place-type candidate decay state |

Chunk stats are internal activity data. They are not final named places.

## Chunk stats key

Chunk stats are indexed by a dimension and chunk coordinate key.

The key is created through:

    WorldMemoryStorageData.chunkStatsKey(dimensionId, chunkX, chunkZ)

Do not manually invent alternate chunk key formats unless migration support is added.

## Named places

Saved places are stored as `NamedPlace`.

Important saved fields include:

| Field | Meaning |
| --- | --- |
| `placeId` | Stable place id |
| `placeType` | Type of place |
| `environment` | Death-site environment or unknown |
| `dimensionId` | Dimension id |
| `center` | Place center position |
| `radius` | Place radius |
| `score` | Place score |
| `createdAtGameTime` | Creation game time |
| `lastUpdatedGameTime` | Last update game time |
| `sourceChunks` | Chunks that contributed to the place |
| `nameRecipe` | Generated name recipe |
| `rarity` | Place rarity |
| `bounds` | Place bounds |
| `stats` | Combined place stats |
| `structureId` | Related structure id |
| `firstDiscoveryKey` | First discovery key |
| `cause` | Cause metadata |
| `biomeId` | Biome id |
| `dominantBiomeId` | Dominant biome id |
| `biomeGroup` | Biome group |
| `biomeTheme` | Biome theme |
| `biomeSource` | Biome source |
| `manualName` | Literal manual name |
| `manuallyRenamed` | Manual rename flag |

Only `NamedPlace` records are player-facing saved places.

## Name recipe storage

Generated names are stored as `NameRecipe`.

Saved fields:

| Field | Meaning |
| --- | --- |
| `nameRecipeVersion` | Name recipe version |
| `styleId` | Name style id |
| `patternKey` | Translation key for the pattern |
| `seed` | Stable generation seed |
| `signature` | Recipe signature |
| `fallbackResolvedName` | Fallback text |
| `selectedTokens` | Selected token ids and requested forms |

Each selected token stores:

| Field | Meaning |
| --- | --- |
| `tokenId` | Token id or literal runtime token |
| `form` | Requested token form |

Do not replace `NameRecipe` with plain text storage.

Manual names should use `manualName` and `manuallyRenamed`.

## Place bounds

Bounds are stored as `PlaceBounds`.

Important fields:

| Field | Meaning |
| --- | --- |
| `dimensionId` | Dimension id |
| `minX` | Minimum X |
| `minY` | Minimum Y |
| `minZ` | Minimum Z |
| `maxX` | Maximum X |
| `maxY` | Maximum Y |
| `maxZ` | Maximum Z |
| `shape` | Bounds shape |
| `centerX` | Bounds center X |
| `centerY` | Bounds center Y |
| `centerZ` | Bounds center Z |
| `radius` | Bounds radius |

Bounds are used for detection, clustering, validation, and recreation suppression.

## Place stats

Combined place stats are stored as `PlaceStats`.

Important fields:

| Field | Meaning |
| --- | --- |
| `eventCount` | Total events |
| `visitCount` | Visits |
| `deathCount` | Deaths |
| `combatEventCount` | Combat events |
| `buildEventCount` | Build events |
| `totalImportance` | Total importance |
| `firstEventGameTime` | First event time |
| `lastEventGameTime` | Last event time |
| `lastEventType` | Last event type |
| `eventTypeCounts` | Per-event-type counters |
| `deathSiteEnvironmentCounts` | Death environment counters |
| `metadataCounts` | Metadata counters |

## Place cause

Cause metadata is stored as `PlaceCause`.

Important fields:

| Field | Meaning |
| --- | --- |
| `causeType` | Main cause type |
| `primaryEventType` | Primary event type |
| `firstDiscoveryKey` | First discovery key |
| `discoveryKind` | Discovery kind |
| `structureId` | Structure id |
| `blockId` | Block id |
| `entityId` | Entity id |
| `bossId` | Boss id |
| `dominantMobType` | Dominant mob type |
| `dominantPassiveMobType` | Dominant passive mob type |
| `dominantHostileMobType` | Dominant hostile mob type |
| `dominantNeutralMobType` | Dominant neutral mob type |
| `dominantValuableBlock` | Dominant valuable block |
| `portalType` | Portal type |
| `fromDimension` | Source dimension |
| `toDimension` | Target dimension |
| `biomeId` | Biome id |
| `dominantBiomeId` | Dominant biome id |
| `biomeGroup` | Biome group |
| `biomeTheme` | Biome theme |
| `biomeSource` | Biome source |
| `deathCause` | Death cause |
| `petName` | Runtime pet name |
| `petType` | Pet entity type |
| `namedMobName` | Runtime named mob name |
| `namedMobType` | Named mob entity type |
| `evidenceCounts` | Supporting evidence counters |

Cause metadata is used by naming, journal display, debug commands, and future compatibility.

## Deleted markers

Deleted places can create `DeletedPlaceMarker` records.

Important fields:

| Field | Meaning |
| --- | --- |
| `deletedMarkerVersion` | Deleted marker version |
| `originalPlaceId` | Original place id |
| `placeType` | Deleted place type |
| `dimensionId` | Dimension id |
| `center` | Place center |
| `radius` | Place radius |
| `bounds` | Place bounds |
| `environment` | Environment |
| `firstDiscoveryKey` | First discovery key |
| `structureId` | Structure id |
| `causeType` | Cause type |
| `deletedGameTime` | Deletion game time |
| `suppressAutoRecreate` | Whether auto-recreation is suppressed |

Deleted markers are important for player control.

Do not bypass them in new generation paths.

## First discoveries

First discovery data is stored as `WorldFirstDiscoveryRecord`.

Important fields:

| Field | Meaning |
| --- | --- |
| `firstEventVersion` | First event version |
| `key` | Storage key |
| `discoveryId` | Discovery id |
| `triggerType` | Trigger type |
| `targetId` | Target id |
| `placeType` | Target place type |
| `weight` | Discovery weight |
| `nameTokens` | Discovery name tokens |
| `sourceEventId` | Source event id |
| `sourceEventType` | Source event type |
| `actorId` | Actor id |
| `playerName` | Player name |
| `position` | Position |
| `gameTime` | Game time |
| `createdAtEpochMillis` | Creation timestamp |
| `structureId` | Structure id |
| `useStructureBounds` | Whether structure bounds are used |
| `fallbackRadius` | Fallback radius |
| `hasStructureBounds` | Whether structure bounds exist |
| `structureBounds` | Optional structure bounds |

First discovery records prevent repeated “first discovery” behavior for the same target.

## First events

The mod also stores first event maps:

    firstWorldEvents
    firstPlayerWorldEvents

Each entry stores:

| Field | Meaning |
| --- | --- |
| `firstEventVersion` | First event version |
| `key` | First-event key |
| `event` | Stored `WorldMemoryEvent` |

`firstWorldEvents` tracks global firsts.

`firstPlayerWorldEvents` tracks player-specific firsts.

## World memory events

Stored world memory events use `WorldMemoryEvent`.

Important fields:

| Field | Meaning |
| --- | --- |
| `firstEventVersion` | Event version |
| `eventId` | Event id |
| `eventType` | Event type |
| `position` | Event position |
| `actorId` | Actor id |
| `subjectId` | Subject id |
| `gameTime` | Game time |
| `createdAtEpochMillis` | Creation timestamp |
| `importance` | Event importance |
| `note` | Optional note |
| `firstDiscoveryKey` | First discovery key |
| `structureId` | Structure id |
| `hasStructureBounds` | Whether structure bounds exist |
| `structureBounds` | Optional structure bounds |

## Event counters

Global event counters are stored as a list.

Each counter entry stores:

| Field | Meaning |
| --- | --- |
| `eventType` | Event type id |
| `count` | Count |

## Journal discovery state

Journal discovery refs are stored under:

    playerDiscoveredPlaces

Each player entry stores:

| Field | Meaning |
| --- | --- |
| `journalVersion` | Journal schema version |
| `playerId` | Player id |
| `placeIds` | Discovered place ids |

Do not add discovered refs for missing active places.

If a place is deleted, stale journal refs should be avoided or cleaned up.

## Candidate decay state

Candidate decay is stored inside chunk stats.

Each candidate decay entry stores:

| Field | Meaning |
| --- | --- |
| `candidateDecayVersion` | Candidate decay version |
| `placeType` | Place type |
| `score` | Current decayed candidate score |
| `lastRelevantEventGameTime` | Last relevant event time |
| `lastDecayGameTime` | Last decay check time |

Candidate decay should affect only unpromoted candidate activity.

It must not reduce or rename existing saved `NamedPlace` records.

## Position storage

Positions are stored as:

| Field | Meaning |
| --- | --- |
| `dimensionId` | Dimension id |
| `x` | X coordinate |
| `y` | Y coordinate |
| `z` | Z coordinate |

This shape is used for centers, event positions, and discovery positions.

## Counter map storage

Counter maps are stored as lists of entries.

Each entry stores:

| Field | Meaning |
| --- | --- |
| `eventType` | Counter key |
| `count` | Counter value |

Despite the field name `eventType`, this helper is also used for some metadata-style counters.

## String list storage

String lists are stored as list entries with:

| Field | Meaning |
| --- | --- |
| `value` | String value |

This is used for lists such as source chunks and journal place ids.

## String map storage

String maps are stored as list entries with:

| Field | Meaning |
| --- | --- |
| `key` | Map key |
| `value` | Map value |

This is used for data such as discovery name tokens.

## Migration behavior

The NBT readers are designed to tolerate some older or partial data.

Examples:

- `worldStateVersion` can fall back to `schemaVersion`;
- old `id` can be read as `placeId`;
- old `type` can be read as `placeType`;
- old `dimension` can be read as `dimensionId`;
- missing radius can be derived from bounds;
- missing place id can receive a legacy generated id;
- missing source chunks can fall back to the center chunk;
- legacy display names can become fallback name recipes.

Migration should be conservative.

It should load old data safely without corrupting new data.

## Validation

`WorldMemoryDataValidator` checks storage consistency.

Useful command:

    /places debug validate

Validation should catch issues such as:

- missing or duplicate ids;
- invalid positions;
- broken bounds;
- invalid names or recipes;
- stale journal refs;
- deleted marker problems;
- inconsistent saved data.

Do not silence validation warnings just to hide a bug.

Fix the underlying data or add a proper migration.

## Repair dry run

Useful command:

    /places debug repair dryrun

Repair dry run should inspect possible fixes without mutating data.

It is useful for diagnosing old development worlds or stale references.

Dry run must not change world memory.

## Export and import

The mod supports export and import commands.

Useful commands:

    /places export
    /places import

Export/import is useful for:

- backups;
- diagnostics;
- moving place data;
- testing duplicate detection;
- release QA.

Import should avoid duplicate semantic places where possible.

Importing into the same world can skip entries as duplicates. That can be expected behavior.

## Storage and permissions

Storage changes must happen server-side.

Client GUI actions should send requests to the server.

The server should validate permissions before changing storage.

Examples:

| Action | Storage effect |
| --- | --- |
| Rename | Sets `manualName` and `manuallyRenamed` |
| Delete | Removes active place and may record a deleted marker |
| Restore | Restores a deleted place when allowed |
| Teleport | Does not change storage |
| Journal discovery | Adds valid discovered place refs |

Do not trust client-side state as authoritative.

## Dedicated server safety

Storage code must be safe on dedicated servers.

Storage code should not import client screens, renderers, or other client-only classes.

Client-only display state belongs in client packages, not storage classes.

## Fabric and NeoForge parity

When changing storage, update and test both loaders.

Checklist:

1. Update shared model if needed.
2. Update Fabric NBT read/write.
3. Update NeoForge NBT read/write.
4. Update validation.
5. Update export/import if affected.
6. Update debug output if affected.
7. Test Fabric persistence.
8. Test NeoForge persistence.
9. Test old data loading if relevant.

## When a schema change is needed

A schema change may be needed when you:

- add a persistent field;
- rename a persistent field;
- remove a persistent field;
- change the meaning of a field;
- change `NameRecipe`;
- change journal discovery state;
- change deleted marker behavior;
- change first discovery state;
- change export/import format.

A schema change is not usually needed for:

- UI-only changes;
- new translations;
- new compat JSON entries;
- new name tokens or patterns;
- new debug output;
- client rendering changes.

## Safe schema change process

When changing saved data:

1. Add or update the model field.
2. Keep old data readable.
3. Add a fallback for missing old fields.
4. Add migration behavior if needed.
5. Update Fabric NBT write.
6. Update Fabric NBT read.
7. Update NeoForge NBT write.
8. Update NeoForge NBT read.
9. Update validation.
10. Update export/import if needed.
11. Test loading an old world.
12. Test saving and reloading a new world.
13. Test `/places debug validate`.

## Do not change casually

Avoid casual changes to:

- `worldStateVersion`;
- NBT key names;
- `NameRecipe` shape;
- `NamedPlace` identity fields;
- `sourceChunks`;
- `firstDiscoveryKey`;
- deleted marker semantics;
- journal discovery refs;
- candidate decay semantics;
- export/import format.

## Testing checklist

After storage changes, test:

1. Fresh world creation.
2. Existing world load.
3. Place creation.
4. Place update.
5. Manual rename.
6. Delete place.
7. Restore place.
8. Journal discovery state.
9. Candidate decay state.
10. First discovery creation.
11. First discovery not duplicating.
12. Boss site or pet memorial with cause metadata.
13. Restart world and confirm persistence.
14. `/places debug validate`.
15. `/places debug repair dryrun`.
16. Fabric build and runtime if Fabric storage changed.
17. NeoForge build and runtime if NeoForge storage changed.

## Common mistakes

### Updating only one loader

Storage changes must be mirrored between Fabric and NeoForge.

### Renaming NBT keys without fallback

Old worlds may fail to load correctly.

### Storing generated names only as plain text

Generated names should use `NameRecipe`.

### Creating stale journal refs

Do not record discovered place ids for places that are no longer active.

### Mutating data in repair dry run

Dry run should not modify storage.

### Making client GUI authoritative

The client should request actions. The server should change storage.

## Recommended validation

Run:

    ./gradlew clean build

Then test in-game:

    /places debug selftest
    /places debug validate
    /places debug repair dryrun

For export/import behavior:

    /places export
    /places import