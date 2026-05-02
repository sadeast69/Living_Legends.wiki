# Networking

This page explains the networking model used by **World Remembers: Living Legends**.

Networking is used for two main client-facing systems:

- place title overlays;
- World Journal requests and responses.

## Core rule

The server is authoritative.

The client can request journal data or request an action, but the server decides what is valid, what the player is allowed to do, and what data is sent back.

Client screens and overlays should display server-approved data only.

## Main payloads

The project currently uses three main gameplay payloads:

| Payload | Direction | Purpose |
| --- | --- | --- |
| `PlaceTitleS2CPayload` | Server to client | Shows or clears the place title overlay |
| `WorldJournalC2SPayload` | Client to server | Requests journal pages or journal actions |
| `WorldJournalS2CPayload` | Server to client | Sends journal page data, status updates, or errors |

Payload ids:

| Payload | Id |
| --- | --- |
| `PlaceTitleS2CPayload` | `living_legends:place_title` |
| `WorldJournalC2SPayload` | `living_legends:world_journal_c2s` |
| `WorldJournalS2CPayload` | `living_legends:world_journal_s2c` |

## Fabric networking

Fabric networking classes are stored under:

    fabric/src/main/java/com/worldremembers/livinglegends/fabric/

Important classes:

| Class | Purpose |
| --- | --- |
| `PlaceTitleS2CPayload` | Fabric title overlay payload |
| `WorldJournalC2SPayload` | Fabric journal request/action payload |
| `WorldJournalS2CPayload` | Fabric journal response payload |
| `WorldJournalService` | Server-side journal handling |
| `WorldJournalClient` | Client-side journal send/receive helper |
| `WorldRemembersLivingLegendsFabricClient` | Client receiver registration |
| `WorldRemembersLivingLegendsFabricPlaceTitles` | Server-side title overlay sending and movement checks |

Fabric uses:

- `PayloadTypeRegistry.playS2C()`
- `PayloadTypeRegistry.playC2S()`
- `ClientPlayNetworking`
- `ServerPlayNetworking`

Before sending S2C payloads, Fabric code should check whether the client can receive the payload when applicable.

## NeoForge networking

NeoForge networking classes are stored under:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/
    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/network/
    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/client/

Important classes:

| Class | Purpose |
| --- | --- |
| `WorldRemembersLivingLegendsNeoForgeNetworking` | Registers NeoForge payload handlers |
| `WorldRemembersLivingLegendsNeoForgeClientNetworking` | Registers NeoForge client handlers and overlay hooks |
| `WorldRemembersLivingLegendsNeoForgeClientBridge` | Bridges server-registered handlers to client-only code |
| `PlaceTitleS2CPayload` | NeoForge title overlay payload |
| `WorldJournalC2SPayload` | NeoForge journal request/action payload |
| `WorldJournalS2CPayload` | NeoForge journal response payload |
| `WorldRemembersLivingLegendsNeoForgeNetworkCodecs` | Shared NeoForge payload codec helpers |
| `WorldJournalService` | Server-side journal handling |
| `WorldJournalClient` | Client-side journal send helper |
| `WorldRemembersLivingLegendsNeoForgePlaceTitles` | Server-side title overlay sending and movement checks |

NeoForge uses:

- `RegisterPayloadHandlersEvent`
- `PayloadRegistrar`
- `playToClient`
- `playToServer`
- `PacketDistributor.sendToPlayer`
- `PacketDistributor.sendToServer`

The current NeoForge registrar protocol string is:

    1

Do not change protocol registration or payload shape casually. If payload shape changes, update both client and server handling.

## Place title payload

`PlaceTitleS2CPayload` is sent from the server to the client.

It is used when:

- a player enters a saved named place;
- a new place is created and should be shown;
- a debug command requests a title preview;
- the server wants to clear the current title.

Fields:

| Field | Meaning |
| --- | --- |
| `placeId` | Saved place id |
| `placeType` | Place type id |
| `nameStyle` | Name style id |
| `manualName` | Whether the title uses a manual name |
| `manualNameText` | Literal manual name text |
| `nameRecipe` | Generated localizable name recipe |
| `serverResolvedFallbackName` | Fallback display name |
| `centerX` | Place center X |
| `centerY` | Place center Y |
| `centerZ` | Place center Z |
| `radius` | Place radius |
| `reason` | Why the title was sent |

Reasons:

| Reason | Meaning |
| --- | --- |
| `ENTERED` | Player entered a saved place |
| `CREATED` | New saved place was created |
| `DEBUG` | Debug command or preview |
| `CLEAR` | Clear the current overlay |

## Place title flow

The normal title flow is:

    Server detects player movement
      -> server checks saved NamedPlace entries
      -> server selects the best matching place
      -> server applies cooldown rules
      -> server sends PlaceTitleS2CPayload
      -> client resolves NameRecipe or manual name
      -> client renders title overlay

The client should not decide which place was entered.

The server decides that.

## Title payload display rules

The client should display:

| Case | Display behavior |
| --- | --- |
| `manualName = true` | Use `manualNameText` literally |
| Valid `nameRecipe` | Resolve using client language |
| Missing or empty recipe | Use `serverResolvedFallbackName` |
| `reason = CLEAR` | Clear current title |

Manual names and runtime literal names should not be translated.

Generated names should resolve through `NameRecipe`.

## World Journal C2S payload

`WorldJournalC2SPayload` is sent from the client to the server.

It is used for:

- opening the journal;
- requesting a page;
- changing filters;
- searching;
- sorting;
- renaming a place;
- deleting a place;
- restoring generated name;
- teleporting;
- creating a custom place;
- refreshing data.

Fields:

| Field | Meaning |
| --- | --- |
| `action` | Requested journal action |
| `page` | Requested page index |
| `pageSize` | Requested page size |
| `tab` | Selected journal tab |
| `searchQuery` | Search text |
| `placeTypeFilter` | Place type filter |
| `dimensionFilter` | Dimension filter |
| `sortMode` | Sort mode |
| `sortDirection` | Sort direction |
| `placeId` | Target place id for actions |
| `text` | Action text, such as rename text |

Actions:

| Action | Meaning |
| --- | --- |
| `OPEN` | Open journal |
| `PAGE` | Request page data |
| `RENAME` | Rename a place |
| `DELETE` | Delete a place |
| `RESTORE_GENERATED` | Restore generated name |
| `TELEPORT` | Teleport to a place |
| `CREATE_CUSTOM` | Create a custom place |
| `REFRESH` | Refresh journal data |

## World Journal S2C payload

`WorldJournalS2CPayload` is sent from the server to the client.

It is used for:

- opening the journal;
- sending page data;
- confirming updates;
- confirming deletion;
- sending errors.

Fields:

| Field | Meaning |
| --- | --- |
| `action` | Response action |
| `totalCount` | Total matching place count |
| `page` | Current page index |
| `pageSize` | Current page size |
| `places` | Page entries |
| `selectedPlaceId` | Selected place id |
| `canManage` | Whether the player can rename/delete/restore |
| `canTeleport` | Whether the player can teleport |
| `showExactCoordinates` | Whether exact coordinates may be shown |
| `messageKey` | Translation key for status/error |
| `messageText` | Fallback status/error text |

Actions:

| Action | Meaning |
| --- | --- |
| `OPEN` | Open journal shell |
| `PAGE` | Send page entries |
| `UPDATED` | A place was updated |
| `DELETED` | A place was deleted |
| `ERROR` | Request failed or was rejected |

## Journal entry payload

Each journal entry contains display-safe data for one place.

Fields:

| Field | Meaning |
| --- | --- |
| `placeId` | Saved place id |
| `placeType` | Place type id |
| `dimension` | Dimension id |
| `centerX` | Center X |
| `centerY` | Center Y |
| `centerZ` | Center Z |
| `radius` | Radius |
| `createdGameTime` | Creation game time |
| `updatedGameTime` | Last update game time |
| `distanceToPlayer` | Distance to player or `-1` if unavailable |
| `nameStyle` | Name style id |
| `manualName` | Whether the place uses a manual name |
| `manualNameText` | Literal manual name text |
| `nameRecipe` | Generated localizable name recipe |
| `serverResolvedFallbackName` | Fallback display name |

The server should send only data the client needs for display and allowed actions.

Do not send raw internal storage data unless it is intentionally part of the public UI payload.

## Journal request flow

Normal journal open flow:

    Player uses World Journal item
      -> client sends WorldJournalC2SPayload OPEN
      -> server checks player and config
      -> server sends WorldJournalS2CPayload OPEN
      -> server sends or client requests PAGE
      -> client renders page

Normal page request flow:

    Client changes page/search/filter/sort
      -> client sends WorldJournalC2SPayload PAGE
      -> server filters and sorts saved NamedPlace entries
      -> server sends WorldJournalS2CPayload PAGE
      -> client updates GUI

## Journal action flow

Example rename flow:

    Client sends RENAME with placeId and text
      -> server checks place exists
      -> server checks player can manage
      -> server sanitizes name
      -> server updates storage
      -> server sends updated page or error

Example delete flow:

    Client sends DELETE with placeId
      -> server checks place exists
      -> server checks player can manage
      -> server deletes place and handles suppression marker
      -> server sends updated page or error

Example teleport flow:

    Client sends TELEPORT with placeId
      -> server checks place exists
      -> server checks player can teleport
      -> server teleports player
      -> server sends updated page or error

The client must not assume that a button press succeeded until the server confirms it.

## Permissions

Permission checks must happen on the server.

Payloads are requests, not commands that automatically succeed.

Expected server-side checks:

| Action | Server check |
| --- | --- |
| Open journal | Player is valid and journal is enabled |
| Page request | Player may view journal data |
| Rename | Player can manage places |
| Delete | Player can manage places |
| Restore generated name | Player can manage places |
| Teleport | Player can teleport |
| Create custom | Player can manage or create places according to config |

Client-side button visibility is only UI.

It is not security.

## NameRecipe over network

Both title and journal payloads send `NameRecipe`.

This is intentional.

The client can resolve generated names using its own language.

Important rules:

- do not replace `NameRecipe` with only a resolved string;
- keep manual names literal;
- keep runtime literal tokens intact;
- include fallback text for safety;
- update Fabric and NeoForge codecs together if `NameRecipe` changes.

## Payload limits

The codecs intentionally limit some list sizes.

Current practical limits:

| Data | Limit |
| --- | --- |
| NameRecipe string list size | `64` |
| Journal entry count in one S2C payload | `128` |

Do not remove size limits without considering malformed payloads, memory usage, and multiplayer safety.

## Error handling

The server should return an error payload when a request cannot be completed.

Examples:

- place id does not exist;
- player lacks permission;
- invalid action;
- invalid or empty rename text;
- teleport is disabled;
- journal data cannot be built;
- client sent stale selected place id.

The client should handle errors without crashing.

Good behavior:

- show fallback message;
- refresh page when needed;
- keep GUI usable;
- avoid desync.

## Server-side safety

Server networking code should:

- validate action type;
- validate place id;
- validate text length and content;
- validate permissions;
- never trust coordinates from the client;
- read current storage from the server;
- save storage after real changes;
- send updated data after real changes.

## Client-side safety

Client networking code should:

- avoid direct storage access;
- avoid server-only classes;
- handle missing payload data gracefully;
- resolve names for display only;
- keep client state temporary;
- render only server-provided entries;
- avoid crashing on stale or empty responses.

## Dedicated server safety

Dedicated server code must not import client-only screens or renderers.

Client-only code should stay in client packages or client initializers.

NeoForge client-only code should stay under:

    neoforge/src/main/java/com/worldremembers/livinglegends/neoforge/client/

Fabric client-only code should stay in the Fabric client initializer and Fabric client classes.

## Adding a new journal field

If a new field needs to appear in the journal GUI:

1. Add the field to the server-side entry builder.
2. Add the field to `WorldJournalS2CPayload.Entry`.
3. Update Fabric read/write logic.
4. Update NeoForge stream codec logic.
5. Update the Fabric GUI.
6. Update the NeoForge GUI.
7. Test old clients are not expected to connect to new server builds unless protocol compatibility is intentionally supported.
8. Test both loaders.

## Adding a new journal action

If a new action is needed:

1. Add the action to `WorldJournalC2SPayload.Action`.
2. Add server-side handling in `WorldJournalService`.
3. Add permission checks.
4. Add validation.
5. Add response behavior.
6. Add client GUI button or trigger.
7. Update Fabric and NeoForge payload handling.
8. Add translations for messages.
9. Test multiplayer denial cases.
10. Test both loaders.

## Adding a new S2C response type

If a new response type is needed:

1. Add the action to `WorldJournalS2CPayload.Action`.
2. Update server response creation.
3. Update client handler.
4. Update GUI state handling.
5. Add fallback handling for unexpected responses.
6. Test both loaders.

## Changing title overlay payload

If `PlaceTitleS2CPayload` changes:

1. Update Fabric payload fields and codec.
2. Update NeoForge payload fields and stream codec.
3. Update title sender code.
4. Update client title renderer/state.
5. Check manual name display.
6. Check generated `NameRecipe` display.
7. Check `CLEAR` behavior.
8. Check debug title command.
9. Test entering saved places.
10. Test dedicated server startup.

## Fabric and NeoForge parity

Any networking behavior change should be tested on both loaders.

Parity checklist:

| Feature | Fabric | NeoForge |
| --- | --- | --- |
| Title payload registered | Check | Check |
| Journal C2S registered | Check | Check |
| Journal S2C registered | Check | Check |
| Journal item opens GUI | Check | Check |
| Page requests work | Check | Check |
| Rename works | Check | Check |
| Delete works | Check | Check |
| Restore generated works | Check | Check |
| Teleport permission works | Check | Check |
| Title overlay appears | Check | Check |
| Clear title works | Check | Check |
| Errors do not crash GUI | Check | Check |

## Debugging networking issues

Useful symptoms and likely causes:

| Symptom | Possible cause |
| --- | --- |
| Journal item does nothing | C2S payload not registered or server handler failed |
| Journal opens empty forever | S2C page payload not sent or client handler failed |
| Rename button appears but fails | Server permission or validation rejected it |
| Teleport button fails | Player lacks teleport permission or teleport disabled |
| Title never appears | S2C title payload not sent, client cannot receive it, or server did not detect entry |
| Title shows fallback only | `NameRecipe` resolution failed or translations missing |
| Dedicated server crashes | Client-only class imported by server path |
| Fabric works but NeoForge does not | Loader-specific registration, codec, or send path mismatch |
| NeoForge works but Fabric does not | Fabric receiver, type registration, or can-send check mismatch |

## Useful commands

For title testing:

    /places debug title

For journal and place data:

    /places list
    /places nearest
    /places info <id|nearest|here>

For validation:

    /places debug selftest
    /places debug validate
    /places debug repair dryrun

For permission behavior, test as:

- singleplayer owner;
- operator;
- non-operator multiplayer player.

## Testing checklist

After networking changes, test:

1. Dedicated server startup.
2. Client joins server.
3. World Journal item opens GUI.
4. Journal page request works.
5. Search request works.
6. Filter request works.
7. Sort request works.
8. Rename request succeeds with permission.
9. Rename request fails without permission.
10. Delete request succeeds with permission.
11. Delete request fails without permission.
12. Restore generated request works.
13. Teleport request succeeds with permission.
14. Teleport request fails without permission.
15. Error payload displays without crash.
16. Title appears when entering a saved place.
17. Title clears when expected.
18. Debug title command works.
19. Generated names resolve from `NameRecipe`.
20. Manual names display literally.
21. Fabric build and runtime.
22. NeoForge build and runtime.

## Common mistakes

### Trusting the client

Do not trust client payloads.

Always validate on the server.

### Reading storage from GUI

The GUI should request data from the server.

It should not read `WorldMemoryStorageData` directly.

### Updating only one loader

Fabric and NeoForge payloads must stay logically equivalent.

### Forgetting NameRecipe

Generated names should keep using `NameRecipe` over the network.

### Sending too much data

Journal payloads should contain display-safe page data, not the entire raw storage.

### Importing client classes on server

Keep screens, renderers, and Minecraft client classes out of server paths.

### Breaking payload shape casually

Payload shape changes affect client-server communication.

Update both sides and both loaders.

## Safe networking rule

A networking change is safe only when:

1. the server still owns world memory;
2. all client requests are validated;
3. Fabric and NeoForge codecs match their payload classes;
4. client-only code stays client-only;
5. dedicated server starts;
6. journal and title overlay still work in-game.