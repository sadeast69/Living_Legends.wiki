# World Journal Architecture

This page explains the World Journal system in **World Remembers: Living Legends**.

The World Journal is the main player-facing interface for browsing, discovering, renaming, deleting, restoring, and managing remembered places.

## Core rule

The World Journal GUI must be server-backed.

The client displays journal data, but the server owns the real world memory state.

Client screens should not read or modify `WorldMemoryStorageData` directly.

## What the World Journal does

The World Journal lets players:

- view saved named places;
- browse nearby places;
- search places;
- sort and filter places;
- open place details;
- rename places if allowed;
- delete places if allowed;
- restore deleted places if allowed;
- teleport if allowed;
- access title overlay settings.

## Main architecture

The World Journal uses a request and response flow:

    Player opens World Journal
      -> client sends journal request
      -> server reads WorldMemoryStorageData
      -> server checks permissions
      -> server builds response payload
      -> client opens or updates GUI
      -> player performs action
      -> client sends action request
      -> server validates action
      -> server updates storage if allowed
      -> server sends updated journal data

This keeps the server authoritative and makes multiplayer behavior safer.

## Main shared concepts

| Concept | Purpose |
| --- | --- |
| `NamedPlace` | Saved place shown in the journal |
| `WorldMemoryStorageData` | Server-side storage source |
| `NameRecipe` | Generated localizable name data |
| `manualName` | Literal player-provided place name |
| `DeletedPlaceMarker` | Deleted-place suppression marker |
| `JournalDiscovery` or discovery refs | Tracks journal-discovered places |
| `PlaceTitleOverlayConfig` | Title overlay settings exposed through journal settings |

## Loader-specific implementation

The GUI exists separately in each loader module, but the behavior should remain equivalent.

### Fabric

Fabric journal code includes:

| Class | Purpose |
| --- | --- |
| `WorldJournalItem` | Fabric journal item |
| `WorldJournalService` | Server-side journal request/action handler |
| `WorldJournalScreen` | Fabric client journal GUI |
| `WorldRemembersLivingLegendsFabricNetworking` | Fabric payload registration |
| `WorldRemembersLivingLegendsFabricClientNetworking` | Fabric client payload handling |

### NeoForge

NeoForge journal code includes:

| Class | Purpose |
| --- | --- |
| `WorldJournalItem` | NeoForge journal item |
| `WorldJournalService` | Server-side journal request/action handler |
| `WorldJournalScreen` | NeoForge client journal GUI |
| `WorldJournalC2SPayload` | Client-to-server journal payload |
| `WorldJournalS2CPayload` | Server-to-client journal payload |
| `WorldRemembersLivingLegendsNeoForgeNetworking` | NeoForge payload registration |
| `WorldRemembersLivingLegendsNeoForgeClientNetworking` | NeoForge client payload handling |
| `WorldRemembersLivingLegendsNeoForgeClientState` | Client-side journal state |

## Journal item

The journal item is registered as:

    world_journal

The item should:

- have max stack size 1;
- open the World Journal GUI on use;
- work in singleplayer;
- work in multiplayer;
- be safe on dedicated servers;
- exist in both Fabric and NeoForge builds.

The item should not contain the entire world memory state itself.

The item opens the interface. The server provides the data.

## GUI layout

The journal GUI is designed as a book-like interface.

Main sections:

| Section | Purpose |
| --- | --- |
| Places | Main list of saved places |
| Nearby | Places near the player |
| Settings | Title overlay and display settings |
| Details panel | Information about the selected place |
| Action buttons | Rename, delete, restore, teleport, close |

The layout should handle:

- long names;
- long descriptions;
- many places;
- different languages;
- small GUI scale;
- large GUI scale;
- Fabric and NeoForge parity.

## Places tab

The Places tab is the main list of remembered places.

It should support:

- pagination;
- search;
- filtering;
- sorting;
- selecting a place;
- showing place type;
- showing distance when available;
- showing dimension;
- showing coordinates when allowed;
- showing generated or manual names correctly.

Only saved `NamedPlace` records should be shown.

Internal candidates should not appear here.

## Nearby tab

The Nearby tab should show places near the player.

Useful behavior:

- list nearby saved places;
- sort by distance;
- show the current dimension;
- avoid showing candidates;
- respect server-provided data.

The server should decide which places are valid and visible.

## Settings tab

The Settings tab is used for player-facing display settings.

The main current purpose is title overlay configuration.

Settings should be handled carefully because some may be client preferences while others may be server-controlled.

The GUI should not silently change server world memory settings unless the server action explicitly supports it.

## Place details

A selected place can show:

- display name;
- type;
- dimension;
- coordinates;
- radius;
- rarity;
- cause;
- description;
- creation or update data when available;
- source or theme context when useful.

Display text should resolve `NameRecipe` correctly on the client.

Manual names should display literally.

Runtime pet and named mob names should display literally.

## Name display

Journal name display must follow the same rules as other display systems.

Generated names:

    resolve from NameRecipe using client language

Manual names:

    display literal manualName

Runtime pet or named mob names:

    preserve literal runtime token

Do not re-run name generation in the GUI.

The GUI should display the name sent or approved by the server.

## Actions

The World Journal can expose several actions.

| Action | Expected behavior |
| --- | --- |
| Rename | Server validates permission and stores manual name |
| Delete | Server validates permission and deletes/suppresses place |
| Restore | Server validates permission and restores deleted place |
| Teleport | Server validates permission and teleports if allowed |
| Refresh | Client requests updated data from server |
| Close | Client closes GUI without changing storage |

Actions must be validated on the server.

The client button being visible or hidden is not enough security.

## Rename behavior

Rename should:

- require permission;
- store a manual literal name;
- preserve the manual name across updates;
- not translate the manual name;
- refresh journal data after success.

Rename should not:

- change `NameRecipe` format;
- force unrelated regeneration;
- bypass permission checks;
- affect other places.

## Delete behavior

Delete should:

- require permission;
- remove the active place from normal listings;
- create or preserve deleted marker behavior when appropriate;
- refresh journal data after success.

Deleted marker suppression is important because it prevents the same old activity from instantly recreating the place.

## Restore behavior

Restore should:

- require permission;
- restore a deleted place when possible;
- update journal data after success;
- not recreate unrelated candidates.

## Teleport behavior

Teleport should:

- require operator or cheats permission by default;
- be handled server-side;
- avoid trusting client-provided coordinates blindly;
- teleport to a safe or intended place position when possible.

Teleport is a convenience/debug/admin action, not normal journal browsing.

## Permissions

Permission checks belong on the server.

Expected default behavior:

| Action | Default access |
| --- | --- |
| View journal | Normal players |
| View places | Normal players |
| Rename | Singleplayer owner or operator |
| Delete | Singleplayer owner or operator |
| Restore | Singleplayer owner or operator |
| Teleport | Operator or cheats |
| Debug-style actions | Operator/debug access |

The GUI may hide buttons for players without permission, but the server must still enforce the rule.

## Client state

Client state should be temporary display state.

Examples:

- selected tab;
- selected place id;
- scroll position;
- current page;
- search text;
- sort mode;
- last received journal response.

Client state should not become the authoritative source of world memory.

## Server-side service

The server-side journal service should:

- read from `WorldMemoryStorageData`;
- resolve what the player is allowed to see;
- build compact response data;
- validate action payloads;
- apply allowed changes;
- save storage when needed;
- send updated journal data back to the client.

The service is the correct place for journal business logic.

## Networking

The journal uses client-to-server and server-to-client payloads.

Typical flow:

    Client -> Server: open/request journal data
    Server -> Client: journal response
    Client -> Server: rename/delete/restore/teleport request
    Server -> Client: updated journal response or error/status response

Payloads should be version-safe and minimal.

Avoid sending unnecessary internal storage data to the client.

## Error handling

The journal should handle server rejection gracefully.

Examples:

- place no longer exists;
- player lacks permission;
- place was already deleted;
- teleport is not allowed;
- invalid payload;
- stale selected place id;
- server failed to resolve data.

Good behavior:

- show updated data;
- disable impossible actions;
- do not crash;
- do not desync client and server state.

## Stale refs

The journal should not keep discovery references to places that no longer exist as active places.

Important rule:

    Do not add discovered refs for missing active places.

When deleting places, journal discovery refs should not leave the GUI permanently pointing at invalid entries.

Validation and repair tools should help detect old stale refs from development worlds.

## Persistence

Journal-related state is stored as part of world memory where needed.

Examples:

- discovered place refs;
- deleted/restored state;
- manual names;
- title overlay settings if stored server-side.

Persistence should survive:

- leaving and rejoining the world;
- server restart;
- client restart;
- loader-specific save/load cycle.

## Dedicated server safety

World Journal server code must be safe on dedicated servers.

Do not import client-only GUI classes from common server paths.

Do not reference Minecraft client classes in server-only handlers.

Keep client-only code in client packages or client initializers.

## Fabric and NeoForge parity

The Fabric and NeoForge journal implementations should behave the same.

Parity expectations:

- item opens GUI;
- list layout behaves similarly;
- generated names resolve correctly;
- long titles wrap correctly;
- long descriptions wrap correctly;
- rename works;
- delete works;
- restore works;
- teleport permission works;
- settings open correctly;
- stale refs are not created;
- multiplayer permissions match.

## Long text handling

The GUI must handle long text safely.

Test cases:

- very long generated place name;
- very long manual name;
- long translated description;
- Russian text;
- English text;
- narrow GUI scale;
- many places in list;
- long coordinates or dimension ids.

Text should wrap or trim cleanly instead of overlapping buttons or leaving the page.

## Localization

The journal should support at least:

- `en_us`;
- `ru_ru`.

Generated names should resolve through `NameRecipe`.

UI labels should use translation keys.

Manual names and runtime literal names should not be translated.

## Relationship to title overlay

The Settings tab may expose title overlay settings.

The title overlay itself is separate from the journal GUI.

The journal can configure or preview settings, but title overlay triggering remains server-authoritative.

## Relationship to commands

Commands and the journal should operate on the same storage and permission logic.

For example:

- renaming from commands and journal should produce compatible results;
- deleting from commands and journal should create equivalent deleted behavior;
- restoring from commands and journal should not desync data.

If behavior differs, server-side shared logic should be extracted instead of duplicating rules.

## Relationship to storage schema

The journal should not require unnecessary storage schema changes.

If a journal feature needs new persistent data:

1. Add the field to shared storage data.
2. Add migration if needed.
3. Update Fabric serialization.
4. Update NeoForge serialization.
5. Update validation.
6. Test old and new worlds.

## Relationship to compat

Compat data can affect journal display indirectly through:

- boss theme names;
- structure themes;
- biome themes;
- mob themes;
- block themes;
- dimension themes;
- generated descriptions.

The journal should display resolved place data. It should not need to know the full compat registry internals.

## Debugging journal issues

Useful commands:

    /places list
    /places nearest
    /places info <id|nearest|here>
    /places debug validate
    /places debug repair dryrun
    /places debug title

For permission issues, test as:

- singleplayer owner;
- operator;
- non-operator multiplayer player.

For persistence issues:

1. Create or modify a place.
2. Close the world or restart server.
3. Reopen the journal.
4. Confirm data is still correct.

## Testing checklist

When changing the journal, test:

1. Open journal with the item.
2. Open journal in a world with no places.
3. Open journal in a world with multiple places.
4. Switch between Places, Nearby, and Settings.
5. Search places.
6. Sort places.
7. Select a place.
8. Display generated names.
9. Display manual names.
10. Display runtime pet or named mob names.
11. Rename a place.
12. Delete a place.
13. Restore a place.
14. Try teleport with permission.
15. Try teleport without permission.
16. Test singleplayer without cheats where relevant.
17. Test multiplayer non-operator behavior.
18. Test long names and descriptions.
19. Restart the world and confirm persistence.
20. Run `/places debug validate`.
21. Test both Fabric and NeoForge if shared behavior changed.

## Common mistakes

### Reading storage directly from the client

Do not do this.

The client GUI should request data through networking.

### Trusting client actions

Do not trust client-side button state or coordinates.

Always validate on the server.

### Forgetting dedicated server safety

Do not import client screens from server code.

### Breaking manual names

Manual names should survive updates and should display literally.

### Showing candidates

The journal should show saved `NamedPlace` records, not internal candidates.

### Leaving stale refs

Do not keep journal discovery refs to missing active places.

### Fixing only one loader

If a journal bug exists in shared behavior, verify both Fabric and NeoForge.

## Safe extension checklist

Before adding a journal feature, ask:

1. Does this need server storage?
2. Does this need a migration?
3. Does this need a new payload field?
4. Does this affect permissions?
5. Does this work in multiplayer?
6. Does this work on dedicated servers?
7. Does this need Fabric and NeoForge implementation?
8. Does this affect translations?
9. Does this affect old worlds?
10. Does `/places debug validate` still pass?

## Recommended validation

Run:

    ./gradlew clean build

Then test in-game:

    /places debug selftest
    /places debug validate

For stale refs:

    /places debug repair dryrun

For title settings:

    /places debug title