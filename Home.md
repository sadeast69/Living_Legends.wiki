# World Remembers: Living Legends Developer Wiki

Welcome to the developer wiki for **World Remembers: Living Legends**.

Living Legends is a Minecraft mod that turns important player moments and world events into named places, journals, and title overlays. It records events such as deaths, battles, boss kills, pet memorials, named mob deaths, valuable discoveries, dimension entries, structure discoveries, and general landmarks.

## Current developer targets

| Target | Value |
| --- | --- |
| Minecraft | 1.21.1 |
| Java | 21 or newer |
| Fabric | Supported |
| NeoForge | Supported |
| Mod id | `living_legends` |
| Current version | 1.0.0 |
| License | MIT |

Fabric currently targets:

- Fabric Loader `>=0.16.14`
- Fabric API `>=0.116.11+1.21.1`
- Minecraft `1.21.1`
- Java `>=21`

NeoForge currently targets:

- NeoForge `21.1.x`
- Minecraft `1.21.1`
- Java `>=21`

## What the mod does

Living Legends remembers meaningful events in a world and turns them into saved places.

Examples include:

- player death sites;
- battlefields;
- slaughter fields;
- first discoveries;
- boss kill sites;
- pet memorials;
- named mob memorials;
- general landmarks.

These places can be viewed and managed through commands, the World Journal item, and client title overlays when entering saved places.

## Main concepts

- `NamedPlace`: a saved place created from world activity.
- `WorldMemoryEvent`: a captured event that can contribute to memory generation.
- `ScoreEngine`: evaluates world activity and thresholds.
- `PlaceClusterer`: groups nearby activity into candidates.
- `NamedPlaceCreator`: creates or updates final saved places.
- `NameRecipe`: stores generated names in a language-aware format.
- World Journal: the item and GUI used to view, manage, and discover places.
- Title overlay: a client display shown when a player enters a saved place.
- Compat registries: data-driven mappings for bosses, structures, biomes, mobs, blocks, and dimensions.

## Recommended reading order

1. [[Developer Overview|Developer-Overview]]
2. [[Project Structure|Project-Structure]]
3. [[Building From Source|Building-From-Source]]
4. [[Core Architecture|Core-Architecture]]
5. [[Named Places System|Named-Places-System]]
6. [[Name Generation and NameRecipe|Name-Generation-and-NameRecipe]]
7. [[World Journal Architecture|World-Journal-Architecture]]
8. [[Compat Registry Guide|Compat-Registry-Guide]]
9. [[Commands and Debug Tools|Commands-and-Debug-Tools]]
10. [[Testing Checklist|Testing-Checklist]]
11. [[Contribution Guidelines|Contribution-Guidelines]]

## Important rule for contributors

Keep changes focused. Avoid modifying storage schema, `NameRecipe`, networking payloads, permissions, journal architecture, title overlay semantics, or compat registry paths unless the change specifically requires it and has a migration or compatibility plan.

## Useful links

- [[Developer Overview|Developer-Overview]]
- [[Project Structure|Project-Structure]]
- [[Building From Source|Building-From-Source]]
- [[Compat Registry Guide|Compat-Registry-Guide]]
- [[Release Checklist|Release-Checklist]]