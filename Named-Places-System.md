# Named Places System

This page explains how the named places system works in **World Remembers: Living Legends**.

Named places are the core feature of the mod. The mod watches meaningful world activity, scores it, groups it into locations, and saves important locations as `NamedPlace` records.

## What is a named place?

A named place is a saved location created from world memory.

Examples:

- a player death site;
- a battlefield;
- a boss kill location;
- a pet memorial;
- a named mob memorial;
- a first discovery;
- a general landmark.

Saved places can appear in:

- `/places` commands;
- World Journal;
- title overlays;
- place-created chat notifications.

## Important rule

Only saved `NamedPlace` records are real player-facing places.

Internal candidates, raw events, and chunk activity should not be displayed as final named places.

## Main classes

| Class | Purpose |
| --- | --- |
| `WorldMemoryEvent` | A captured world event |
| `ChunkMemoryStats` | Aggregated activity for a chunk |
| `ScoreEngine` | Scores activity and creates candidates |
| `PlaceCandidate` | Internal candidate before clustering |
| `PlaceClusterer` | Groups nearby candidates and chunk activity |
| `PlaceCluster` | Cluster that may become a saved place |
| `NamedPlaceCreator` | Creates or updates saved places |
| `NamedPlace` | Final saved player-facing place |
| `DeletedPlaceMarker` | Prevents deleted places from being recreated immediately |
| `PlaceGenerationLimits` | Per-type generation distances and limits |
| `PlaceSpacingRules` | Extra spacing logic, especially for general landmarks |

## Basic pipeline

The system works like this:

    World activity
      -> WorldMemoryEvent
      -> ChunkMemoryStats
      -> ScoreEngine
      -> PlaceCandidate
      -> PlaceClusterer
      -> PlaceCluster
      -> NamedPlaceCreator
      -> NamedPlace
      -> Storage, Journal, Commands, Titles, Notifications

## World activity

World activity can come from many gameplay events.

Examples:

| Activity | Possible result |
| --- | --- |
| Player death | `DEATH_SITE` |
| Repeated combat | `BATTLEFIELD` |
| Passive mob killing | `SLAUGHTER_FIELD` |
| Boss kill | `BOSS_SITE` |
| Pet death | `PET_MEMORIAL` |
| Named mob death | `NAMED_MOB_MEMORIAL` |
| First structure discovery | `FIRST_DISCOVERY` |
| First valuable block discovery | `FIRST_DISCOVERY` |
| First dimension discovery | `FIRST_DISCOVERY` |
| Portal usage | `PORTAL_LANDMARK` or `DIMENSION_THRESHOLD` |
| General player activity | `GENERAL_LANDMARK` |

The exact event hooks are loader-specific, but the stored activity and generation behavior should stay consistent through common code.

## `NamedPlace`

`NamedPlace` is the final saved model.

It stores information such as:

| Field | Meaning |
| --- | --- |
| `placeId` | Stable unique id |
| `placeType` | Type of place |
| `environment` | Environment metadata, especially for death sites |
| `dimensionId` | Dimension id |
| `center` | Center position |
| `radius` | Display and detection radius |
| `score` | Generated importance score |
| `createdAtGameTime` | Creation game time |
| `lastUpdatedGameTime` | Last update game time |
| `sourceChunks` | Chunks that contributed to the place |
| `nameRecipe` | Generated language-aware name |
| `rarity` | Rarity derived from stats and score |
| `bounds` | Bounds of the contributing activity |
| `stats` | Combined place statistics |
| `structureId` | Related structure id, if any |
| `firstDiscoveryKey` | First-discovery key, if any |
| `cause` | Cause metadata |
| `biomeId` | Biome id, if known |
| `dominantBiomeId` | Dominant biome id, if known |
| `biomeGroup` | Resolved biome group |
| `biomeTheme` | Resolved biome theme |
| `biomeSource` | Source of biome theme |
| `manualName` | Player-provided name |
| `manuallyRenamed` | Whether the place has a manual name |

## Place types

The project currently defines these `PlaceType` values:

| Type | Id |
| --- | --- |
| `UNKNOWN` | `unknown` |
| `CAMP` | `camp` |
| `SETTLEMENT` | `settlement` |
| `DEATH_SITE` | `death_site` |
| `BATTLEFIELD` | `battlefield` |
| `SLAUGHTER_FIELD` | `slaughter_field` |
| `PVP_ARENA` | `pvp_arena` |
| `MINING_SITE` | `mining_site` |
| `PORTAL_LANDMARK` | `portal_landmark` |
| `GENERAL_LANDMARK` | `general_landmark` |
| `FIRST_DISCOVERY` | `first_discovery` |
| `BOSS_SITE` | `boss_site` |
| `PET_MEMORIAL` | `pet_memorial` |
| `NAMED_MOB_MEMORIAL` | `named_mob_memorial` |
| `RAID_SITE` | `raid_site` |
| `DIMENSION_THRESHOLD` | `dimension_threshold` |
| `GRAVE` | `grave` |
| `LANDMARK` | `landmark` |
| `MINE` | `mine` |
| `FARM` | `farm` |
| `WORKSHOP` | `workshop` |
| `ROAD` | `road` |
| `PORTAL_SITE` | `portal_site` |
| `CUSTOM` | `custom` |

Some values are active gameplay categories. Others are compatibility, future-proofing, manual, or legacy-oriented categories.

## Main active types

### `DEATH_SITE`

Created from player deaths.

Death sites can use environment metadata to distinguish different kinds of death locations, such as surface, underground, cave, or other detected context.

Death sites should not be merged too aggressively when their environment is meaningfully different.

### `BATTLEFIELD`

Created from significant hostile combat activity.

This type is used when an area has enough combat activity to feel like a remembered battlefield.

### `SLAUGHTER_FIELD`

Created from heavy passive mob killing activity.

This is separate from normal battle activity because passive mob farms or mass animal deaths have a different theme and naming context.

### `FIRST_DISCOVERY`

Created from first-time discoveries.

Examples include:

- first structure discovery;
- first valuable block discovery;
- first dimension discovery;
- first boss kill discovery.

The `firstDiscoveryKey` field is important for this type.

### `BOSS_SITE`

Created from boss kill activity.

Boss site naming can use boss ids and compat registry boss themes.

### `PET_MEMORIAL`

Created when a tamed or owned pet dies.

Pet memorials should preserve the runtime pet name as a literal token.

Pet detection has priority over generic named mob detection.

### `NAMED_MOB_MEMORIAL`

Created when a named non-pet mob dies.

The runtime mob name should be preserved as a literal token.

This type should not steal deaths that should become `PET_MEMORIAL`.

### `GENERAL_LANDMARK`

Created from broader general activity.

This type is intentionally spaced out so the world does not become crowded with low-importance landmarks.

General landmarks should not block more specific place types.

## Place priority

Some place types have higher priority than others.

Priority is used when multiple possible places overlap or compete.

Lower number means higher priority.

| Type | Priority rank |
| --- | --- |
| `PET_MEMORIAL` | 10 |
| `NAMED_MOB_MEMORIAL` | 20 |
| `BOSS_SITE` | 30 |
| `RAID_SITE` | 40 |
| `FIRST_DISCOVERY` | 50 |
| `DIMENSION_THRESHOLD` | 60 |
| `PORTAL_LANDMARK` | 60 |
| `DEATH_SITE` | 70 |
| `PVP_ARENA` | 80 |
| `BATTLEFIELD` | 90 |
| `SLAUGHTER_FIELD` | 100 |
| `MINING_SITE` | 110 |
| `SETTLEMENT` | 120 |
| `GENERAL_LANDMARK` | 1000 |
| Other types | 500 |

This is why specific places can suppress or outrank generic landmarks.

## `PlaceCandidate`

`PlaceCandidate` is an internal candidate produced before a final place exists.

It stores:

| Field | Meaning |
| --- | --- |
| `candidateId` | Candidate id |
| `placeType` | Candidate type |
| `sourceChunkId` | Source chunk |
| `bounds` | Candidate bounds |
| `score` | Candidate score |
| `threshold` | Required threshold |
| `activityCount` | Raw activity count |
| `rarity` | Candidate rarity |
| `reason` | Diagnostic reason |

Candidates are useful for scoring and debug output, but they should not be shown as final saved places.

## `PlaceCluster`

`PlaceCluster` groups nearby candidate activity into a possible final place.

It stores:

| Field | Meaning |
| --- | --- |
| `clusterId` | Cluster id |
| `placeType` | Cluster type |
| `dimensionId` | Dimension id |
| `environment` | Environment metadata |
| `centerX`, `centerY`, `centerZ` | Cluster center |
| `minY`, `maxY` | Vertical range |
| `radius` | Cluster radius |
| `totalScore` | Total score |
| `scoreThreshold` | Required score |
| `rawCount` | Raw activity count |
| `requiredRawCount` | Required raw count |
| `candidate` | Whether this is still only a candidate |
| `priorityRank` | Place priority |
| `seedChunkId` | Seed chunk |
| `combinedStats` | Combined statistics |
| `includedChunks` | Chunks included in the cluster |
| `bounds` | Cluster bounds |
| `structureId` | Structure id, if any |
| `firstDiscoveryKey` | Discovery key, if any |
| `cause` | Cause metadata |
| `biomeId` | Biome id |
| `dominantBiomeId` | Dominant biome |
| `biomeGroup` | Biome group |
| `biomeTheme` | Biome theme |
| `biomeSource` | Biome theme source |

`NamedPlaceCreator` uses the cluster to create or update the final `NamedPlace`.

## Place creation

`NamedPlaceCreator` is responsible for promoting a cluster into a saved place.

It must check:

- whether the cluster is valid;
- whether a deleted marker suppresses the place;
- whether an existing place should be updated instead;
- whether a nearby higher-priority place blocks the candidate;
- whether a general landmark is too close to existing places;
- whether the name recipe can be generated;
- whether the resulting place can be stored safely.

## Place update

When new activity happens near an existing compatible place, the system may update that place instead of creating a duplicate.

An update can affect:

- score;
- stats;
- bounds;
- radius;
- source chunks;
- last updated game time.

Existing names should not be casually regenerated.

Manual names must be preserved.

## Duplicate prevention

The generator should avoid duplicate places from the same activity.

Duplicate prevention considers:

- dimension;
- distance;
- place type;
- priority;
- environment compatibility;
- merge distance;
- same-type spacing;
- deleted marker suppression.

This is especially important in busy multiplayer worlds.

## Deleted marker suppression

When a place is deleted, the mod can create a `DeletedPlaceMarker`.

This marker prevents the same old activity from immediately creating the same place again.

Expected behavior:

- deleting a place suppresses auto-recreation;
- clearing deleted markers can allow recreation from existing activity;
- debug commands can inspect or clear deleted markers.

Useful commands:

    /places deleted list
    /places deleted clear <markerId>
    /places deleted clear all

Do not remove deleted marker behavior unless there is a clear replacement.

## General landmark spacing

`GENERAL_LANDMARK` has special spacing rules.

The purpose is to prevent the world from filling with too many generic landmarks.

The spacing system can:

- allow a new general landmark;
- merge into a nearby general landmark;
- suppress a candidate that is too close to another general landmark;
- suppress a candidate that is too close to any existing named place.

Useful debug command:

    /places debug spacing

General landmarks should stay lower priority than specific places like boss sites, death sites, pet memorials, and first discoveries.

## Candidate decay

Candidate decay reduces old unpromoted activity over time.

Decay should affect only activity that has not become a saved place.

Decay should not:

- lower the score of an existing `NamedPlace`;
- rename an existing place;
- shrink an existing place;
- remove source chunks from a saved place.

Useful debug command:

    /places debug decay

## Cause metadata

`PlaceCause` describes why a place exists.

Important cause types include:

| Cause type | Meaning |
| --- | --- |
| `PLAYER_DEATHS` | Player death activity |
| `MOB_BATTLE` | Combat activity |
| `PASSIVE_SLAUGHTER` | Passive mob killing |
| `PVP` | Player versus player activity |
| `MINING` | Mining activity |
| `PORTAL_USAGE` | Portal activity |
| `VISITS` | General visits |
| `SETTLEMENT` | Settlement activity |
| `FIRST_STRUCTURE_DISCOVERY` | First structure discovery |
| `FIRST_BLOCK_DISCOVERY` | First valuable block discovery |
| `FIRST_DIMENSION_DISCOVERY` | First dimension discovery |
| `FIRST_BOSS_KILL` | First boss kill discovery |
| `BOSS_KILL` | Boss kill |
| `PET_DEATH` | Pet death |
| `NAMED_MOB_DEATH` | Named mob death |
| `RAID` | Raid activity |
| `DIMENSION_THRESHOLD` | Dimension threshold activity |
| `CUSTOM` | Custom cause |
| `UNKNOWN` | Unknown cause |

Cause metadata is important for naming, diagnostics, journal descriptions, and future compatibility.

## Name generation connection

A newly created place receives a generated `NameRecipe`, unless it is manually named.

The place generation system passes context into name generation, including:

- place type;
- cause type;
- environment;
- structure id;
- first discovery key;
- entity id;
- boss id;
- block id;
- biome metadata;
- dominant mob type;
- portal or dimension data.

See [[Name Generation and NameRecipe|Name-Generation-and-NameRecipe]] for details.

## Storage connection

Saved named places are stored in `WorldMemoryStorageData`.

Loader-specific storage code persists this data.

Fabric uses its persistent state bridge.

NeoForge uses `SavedData`.

The logical data model should stay equivalent across both loaders.

## Journal connection

The World Journal reads named place data through server payloads.

The client GUI should not directly read storage.

Journal actions, such as rename, delete, restore, or teleport, must be checked on the server.

## Title overlay connection

The title overlay should trigger only for saved `NamedPlace` records.

The server decides when a player enters a saved place.

The client displays the title sent by the server.

Candidates and raw activity must not trigger title overlays.

## Notification connection

Place-created notifications should fire when a new saved place is created.

They should not fire for internal candidates.

Notifications must respect config options and rate limits.

## Debug commands

Useful commands for this system:

    /places list
    /places nearest
    /places info <id|nearest|here>
    /places create <type> <radius> <name>
    /places rename <id|nearest|here> <new_name>
    /places delete <id|nearest|here>
    /places regenerate <id|nearest|here> [force]
    /places regenerate all [force]
    /places debug selftest
    /places debug validate
    /places debug repair dryrun
    /places debug chunk
    /places debug nearby
    /places debug farm
    /places debug spacing
    /places debug decay
    /places debug title

## Testing named places

When changing this system, test at least:

1. A player death creates or updates a death site.
2. Repeated combat creates or updates a battlefield.
3. A boss kill creates a boss site.
4. A named tamed pet death creates a pet memorial.
5. A named non-pet mob death creates a named mob memorial.
6. A first discovery creates a first discovery place.
7. A general landmark does not spam the area.
8. Deleting a place suppresses immediate recreation.
9. Clearing deleted markers allows expected recreation.
10. Existing manual names survive updates.
11. Existing generated names are not regenerated unexpectedly.
12. The World Journal shows only saved places.
13. The title overlay triggers only for saved places.
14. Data persists after restarting the world.

## Common mistakes

### Showing candidates as real places

Do not show `PlaceCandidate` or unfinished `PlaceCluster` data as final places.

Only `NamedPlace` is player-facing.

### Regenerating names during unrelated updates

Do not rename an existing place just because new activity updated its score or bounds.

Manual names must be preserved.

### Weakening general landmark spacing

General landmarks are intentionally sparse.

Do not make them too common unless the config and tests are updated.

### Bypassing deleted markers

Deleted marker suppression is player control.

Do not ignore it in new generation paths.

### Adding loader-specific behavior to common logic

Common logic should not depend on Fabric or NeoForge APIs.

Add loader glue in the loader module instead.

### Adding client-only logic to server paths

Client-only classes must not be referenced by dedicated server code.

## Safe extension checklist

Before changing named place behavior, ask:

1. Does this affect existing saved worlds?
2. Does this need a storage migration?
3. Does this change `NameRecipe` behavior?
4. Does this affect both Fabric and NeoForge?
5. Does this need a new debug command or validator check?
6. Does this preserve deleted marker suppression?
7. Does this preserve manual names?
8. Does this keep the server authoritative?

## Recommended validation

Run a build:

    ./gradlew clean build

Then test in-game:

    /places debug selftest
    /places debug validate
    /places debug repair dryrun

For spacing or recreation issues, also test:

    /places debug spacing
    /places deleted list

For title behavior, test:

    /places debug title