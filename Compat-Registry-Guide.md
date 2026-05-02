# Compat Registry Guide

This page explains the data-driven compatibility registry system in **World Remembers: Living Legends**.

Compat registries let datapacks, built-in resources, or optional integration code teach Living Legends about modded bosses, structures, biomes, mobs, blocks, and dimensions.

## What compat registries are for

Compat registries help the mod understand modded content without hardcoding every supported mod into core logic.

They can improve:

- boss site creation;
- first discovery places;
- generated names;
- biome-themed names;
- mob-themed battlefields;
- valuable block discoveries;
- dimension entry discoveries;
- portal and dimension-themed places.

## Main rule

Prefer data-driven JSON compat whenever possible.

Use code/API compat only when JSON data is not enough.

## Registry categories

Living Legends currently supports six data-driven registry folders:

| Folder | Purpose |
| --- | --- |
| `boss_themes` | Boss entity themes |
| `structure_themes` | Structure discovery themes |
| `biome_themes` | Biome and biome group themes |
| `mob_themes` | Mob combat and memorial themes |
| `block_themes` | Valuable block and mining themes |
| `dimension_themes` | Dimension and portal themes |

## Resource location

Built-in compat JSON lives under:

    data/living_legends/world_remembers/

A datapack or another mod can provide files under:

    data/<namespace>/world_remembers/<registry_folder>/<file>.json

Examples:

    data/my_compat/world_remembers/boss_themes/cataclysm.json
    data/my_compat/world_remembers/structure_themes/twilight_forest.json
    data/my_compat/world_remembers/biome_themes/regions_unexplored.json
    data/my_compat/world_remembers/mob_themes/alexs_mobs.json
    data/my_compat/world_remembers/block_themes/ores.json
    data/my_compat/world_remembers/dimension_themes/aether.json

The namespace does not have to be `living_legends`.

## Built-in loader resources

Fabric built-in compat JSON is stored under:

    fabric/src/main/resources/data/living_legends/world_remembers/

NeoForge built-in compat JSON is stored under:

    neoforge/src/main/resources/data/living_legends/world_remembers/

When adding built-in compat that should exist in both release jars, add it to both loader resource folders.

## JSON file shape

A compat JSON file can contain one entry directly:

    {
      "entity": "examplemod:ancient_king",
      "bossTheme": "ancient_king",
      "placeType": "BOSS_SITE",
      "causeType": "BOSS_KILL",
      "priority": 100,
      "enabled": true
    }

Or it can contain multiple entries under `entries`:

    {
      "entries": [
        {
          "entity": "examplemod:ancient_king",
          "bossTheme": "ancient_king",
          "placeType": "BOSS_SITE",
          "causeType": "BOSS_KILL",
          "priority": 100,
          "enabled": true
        },
        {
          "entity": "examplemod:forgotten_dragon",
          "bossTheme": "forgotten_dragon",
          "placeType": "BOSS_SITE",
          "causeType": "BOSS_KILL",
          "priority": 100,
          "enabled": true
        }
      ]
    }

For most compat packs, the `entries` format is preferred.

## Common fields

Many registry entries share these fields:

| Field | Meaning |
| --- | --- |
| `id` | Optional stable entry id |
| `priority` | Higher priority wins when multiple exact entries match |
| `enabled` | Whether the entry is active |
| `replace` | Reserved field; do not rely on it as the main override mechanism |
| `tags` | Optional descriptive tags for some registries |

Default datapack priority is higher than built-in priority, so datapack entries can override built-in mappings by using a higher or equal priority exact match.

## Priority

Priority is used when several entries match the same exact id.

Higher priority wins.

Recommended values:

| Priority | Use |
| --- | --- |
| `10` | Built-in fallback style |
| `100` | Normal datapack or mod compat |
| `200` | Strong override |
| `500+` | Special override only when necessary |

Do not use very high priority values unless the pack intentionally needs to override other compat data.

## Exact ids are safest

Use exact ids whenever possible:

    "entity": "minecraft:wither"
    "block": "minecraft:diamond_ore"
    "structure": "minecraft:stronghold"
    "biome": "minecraft:plains"
    "dimension": "minecraft:the_nether"

Some JSON models accept tag-style fields such as `entityTag`, `blockTag`, or `biomeTag`, but exact id entries are the safest and easiest to debug.

The lookup debug commands check exact ids.

## Boss themes

Boss themes tell Living Legends that an entity should be treated as a boss or boss-like enemy.

Folder:

    world_remembers/boss_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `entity` | Boss entity id |
| `bossTheme` | Theme token used by naming and cause context |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `placeType` | `BOSS_SITE` | Place type created for this boss |
| `causeType` | `BOSS_KILL` | Cause type |
| `priority` | `100` | Match priority |
| `enabled` | `true` | Whether entry is active |
| `tags` | `[]` | Descriptive tags |

Example:

    {
      "entries": [
        {
          "entity": "cataclysm:ender_guardian",
          "bossTheme": "ender_guardian",
          "placeType": "BOSS_SITE",
          "causeType": "BOSS_KILL",
          "priority": 100,
          "enabled": true,
          "tags": ["end", "guardian"]
        }
      ]
    }

Use boss themes for entities that should create boss kill sites or first boss discovery context.

## Structure themes

Structure themes tell Living Legends how to treat structure discoveries.

Folder:

    world_remembers/structure_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `structure` | Structure id |
| `structureTheme` | Theme token used for naming |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `placeType` | `FIRST_DISCOVERY` | Place type |
| `discoveryKind` | `structure` | Discovery kind |
| `priority` | `100` | Match priority |
| `useStructureBounds` | `true` | Whether structure bounds should influence the place |
| `enabled` | `true` | Whether entry is active |
| `tags` | `[]` | Descriptive tags |

Example:

    {
      "entries": [
        {
          "structure": "twilightforest:lich_tower",
          "structureTheme": "lich_tower",
          "placeType": "FIRST_DISCOVERY",
          "discoveryKind": "structure",
          "priority": 100,
          "useStructureBounds": true,
          "enabled": true,
          "tags": ["tower", "boss"]
        }
      ]
    }

Use structure themes for dungeons, towers, castles, ruins, temples, and other important generated locations.

## Biome themes

Biome themes help generated places use environmental flavor.

Folder:

    world_remembers/biome_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `biome` or `biomeTag` | Biome id or biome tag |
| `biomeTheme` | Theme token used by naming |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `biomeGroup` | Same as `biomeTheme` | Larger biome group |
| `priority` | `100` | Match priority |
| `enabled` | `true` | Whether entry is active |

Example:

    {
      "entries": [
        {
          "biome": "regions_unexplored:redwoods",
          "biomeTheme": "redwood_forest",
          "biomeGroup": "forest",
          "priority": 100,
          "enabled": true
        }
      ]
    }

Use biome themes to make names feel connected to the area where a place was created.

## Mob themes

Mob themes describe normal mobs for combat places, mob-heavy areas, and naming context.

Folder:

    world_remembers/mob_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `entity` or `entityTag` | Entity id or entity tag |
| `mobTheme` | Theme token used by naming |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `mobGroup` | Empty | Larger mob group |
| `combatRole` | `unknown` | Combat role |
| `placeType` | `UNKNOWN` | Suggested place type |
| `priority` | `100` | Match priority |
| `enabled` | `true` | Whether entry is active |

Common `combatRole` values:

| Role | Meaning |
| --- | --- |
| `hostile` | Hostile enemy |
| `neutral` | Neutral but combat-capable mob |
| `passive` | Passive mob |
| `boss` | Boss-like mob |
| `unknown` | Unknown role |

Example:

    {
      "entries": [
        {
          "entity": "alexsmobs:warped_mosco",
          "mobTheme": "warped_mosco",
          "mobGroup": "insect",
          "combatRole": "hostile",
          "placeType": "BATTLEFIELD",
          "priority": 100,
          "enabled": true
        }
      ]
    }

Use mob themes for enemies that should influence battlefield names or combat context.

## Block themes

Block themes describe valuable blocks and mining discoveries.

Folder:

    world_remembers/block_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `block` or `blockTag` | Block id or block tag |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `blockTheme` | Empty | Theme token for block naming |
| `miningTheme` | Same as `blockTheme` | Theme token for mining context |
| `valuable` | `false` | Whether this block can trigger valuable discovery behavior |
| `firstDiscoveryKey` | Empty | Stable first-discovery key |
| `priority` | `100` | Match priority |
| `enabled` | `true` | Whether entry is active |

Example:

    {
      "entries": [
        {
          "block": "examplemod:mythril_ore",
          "blockTheme": "mythril",
          "miningTheme": "mythril",
          "valuable": true,
          "firstDiscoveryKey": "examplemod:first_mythril_ore_mined",
          "priority": 100,
          "enabled": true
        }
      ]
    }

Use block themes for rare ores, ancient blocks, relic blocks, or progression-related materials.

If `valuable` is true and `firstDiscoveryKey` is set, the block can contribute to first discovery behavior.

## Dimension themes

Dimension themes describe dimensions and portal/dimension discovery context.

Folder:

    world_remembers/dimension_themes/

Required fields:

| Field | Meaning |
| --- | --- |
| `dimension` | Dimension id |
| `dimensionTheme` | Theme token used by naming |

Optional fields:

| Field | Default | Meaning |
| --- | --- | --- |
| `portalTheme` | Empty | Portal theme token |
| `firstDiscoveryKey` | Empty | Stable first-discovery key |
| `priority` | `100` | Match priority |
| `enabled` | `true` | Whether entry is active |

Example:

    {
      "entries": [
        {
          "dimension": "aether:the_aether",
          "dimensionTheme": "aether",
          "portalTheme": "aether",
          "firstDiscoveryKey": "aether:first_aether_entry",
          "priority": 100,
          "enabled": true
        }
      ]
    }

Use dimension themes for major modded dimensions.

## Example compat datapack layout

Example datapack:

    LivingLegendsExampleCompat/
      pack.mcmeta
      data/
        example_compat/
          world_remembers/
            boss_themes/
              bosses.json
            structure_themes/
              structures.json
            biome_themes/
              biomes.json
            mob_themes/
              mobs.json
            block_themes/
              blocks.json
            dimension_themes/
              dimensions.json

Use a valid `pack.mcmeta` for Minecraft 1.21.1.

## Example all-in-one boss file

Path:

    data/example_compat/world_remembers/boss_themes/cataclysm.json

Content:

    {
      "entries": [
        {
          "entity": "cataclysm:ender_guardian",
          "bossTheme": "ender_guardian",
          "placeType": "BOSS_SITE",
          "causeType": "BOSS_KILL",
          "priority": 100,
          "enabled": true,
          "tags": ["end", "guardian"]
        },
        {
          "entity": "cataclysm:netherite_monstrosity",
          "bossTheme": "netherite_monstrosity",
          "placeType": "BOSS_SITE",
          "causeType": "BOSS_KILL",
          "priority": 100,
          "enabled": true,
          "tags": ["nether", "construct"]
        }
      ]
    }

## Example structure file

Path:

    data/example_compat/world_remembers/structure_themes/twilight_forest.json

Content:

    {
      "entries": [
        {
          "structure": "twilightforest:lich_tower",
          "structureTheme": "lich_tower",
          "placeType": "FIRST_DISCOVERY",
          "discoveryKind": "structure",
          "priority": 100,
          "useStructureBounds": true,
          "enabled": true,
          "tags": ["tower", "boss"]
        },
        {
          "structure": "twilightforest:labyrinth",
          "structureTheme": "labyrinth",
          "placeType": "FIRST_DISCOVERY",
          "discoveryKind": "structure",
          "priority": 100,
          "useStructureBounds": true,
          "enabled": true,
          "tags": ["maze", "underground"]
        }
      ]
    }

## Example biome file

Path:

    data/example_compat/world_remembers/biome_themes/regions_unexplored.json

Content:

    {
      "entries": [
        {
          "biome": "regions_unexplored:redwoods",
          "biomeTheme": "redwood_forest",
          "biomeGroup": "forest",
          "priority": 100,
          "enabled": true
        },
        {
          "biome": "regions_unexplored:baobab_savanna",
          "biomeTheme": "savanna",
          "biomeGroup": "savanna",
          "priority": 100,
          "enabled": true
        }
      ]
    }

## Example block file

Path:

    data/example_compat/world_remembers/block_themes/ores.json

Content:

    {
      "entries": [
        {
          "block": "examplemod:mythril_ore",
          "blockTheme": "mythril",
          "miningTheme": "mythril",
          "valuable": true,
          "firstDiscoveryKey": "examplemod:first_mythril_ore_mined",
          "priority": 100,
          "enabled": true
        }
      ]
    }

## Example dimension file

Path:

    data/example_compat/world_remembers/dimension_themes/aether.json

Content:

    {
      "entries": [
        {
          "dimension": "aether:the_aether",
          "dimensionTheme": "aether",
          "portalTheme": "aether",
          "firstDiscoveryKey": "aether:first_aether_entry",
          "priority": 100,
          "enabled": true
        }
      ]
    }

## Reloading compat data

Compat registry JSON is loaded as server data.

After editing a datapack, use Minecraft data reload or restart the world/server.

Typical command:

    /reload

Then check the loaded registry state with debug commands.

## Debug commands

Use these commands to inspect compat data:

    /places debug compat
    /places debug compat summary
    /places debug compat lookup boss <id>
    /places debug compat lookup structure <id>
    /places debug compat lookup biome <id>
    /places debug compat lookup mob <id>
    /places debug compat lookup block <id>
    /places debug compat lookup dimension <id>

Examples:

    /places debug compat lookup boss minecraft:wither
    /places debug compat lookup structure minecraft:stronghold
    /places debug compat lookup biome minecraft:plains
    /places debug compat lookup mob minecraft:creeper
    /places debug compat lookup block minecraft:diamond_ore
    /places debug compat lookup dimension minecraft:the_nether

For a modded compat pack:

    /places debug compat lookup boss cataclysm:ender_guardian
    /places debug compat lookup structure twilightforest:lich_tower
    /places debug compat lookup biome regions_unexplored:redwoods
    /places debug compat lookup block examplemod:mythril_ore
    /places debug compat lookup dimension aether:the_aether

## Validation

After adding compat data, run:

    /places debug compat summary
    /places debug selftest
    /places debug validate

If the entry does not appear, check:

- file path;
- folder name;
- JSON syntax;
- required fields;
- exact id spelling;
- namespace spelling;
- whether the datapack is enabled;
- whether `/reload` was run;
- server log warnings.

## Unresolved ids

Unresolved or missing mod ids should not crash the server.

A compat entry can exist even if the target mod is not installed.

This is useful for general compat packs that support several optional mods.

However, the entry will only affect gameplay when the matching content exists in the loaded game.

## Data compat vs code/API compat

### Data compat

Use data compat for:

- boss themes;
- structure themes;
- biome themes;
- mob themes;
- block themes;
- dimension themes.

This should be the default choice.

### Code/API compat

Use code/API compat only when integration needs runtime behavior that JSON cannot describe.

Examples:

- map marker APIs;
- claim APIs;
- external discovery callbacks;
- another mod's custom event API.

Code/API compat must be optional unless there is a strong reason for a hard dependency.

## Optional integration rules

Optional integrations should:

- not crash if the target mod is missing;
- not require the target mod as a mandatory dependency unless intended;
- avoid direct class loading from common code;
- use loader-specific bridges where needed;
- use a no-op fallback when the target mod is not installed;
- keep core Living Legends behavior working without the integration.

## Public API note

`WorldRemembersCompatApi` provides a small string-id based compat surface for registering or querying compat definitions from code.

For most external compatibility, JSON is still preferred.

Use code registration only when a datapack cannot express the needed behavior.

## Adding built-in compat

When adding built-in compat to the mod itself:

1. Add JSON files to Fabric resources.
2. Add matching JSON files to NeoForge resources.
3. Use the same logical registry paths on both loaders.
4. Run a clean build.
5. Check that both release jars contain the JSON files.
6. Run compat lookup commands in-game.
7. Run `/places debug selftest`.
8. Run `/places debug validate`.

Required resource paths:

    fabric/src/main/resources/data/living_legends/world_remembers/<registry_folder>/<file>.json
    neoforge/src/main/resources/data/living_legends/world_remembers/<registry_folder>/<file>.json

## Adding external datapack compat

When adding compat as a standalone datapack:

1. Create a valid datapack.
2. Add JSON under `data/<namespace>/world_remembers/<registry_folder>/`.
3. Enable the datapack in the world.
4. Run `/reload`.
5. Run lookup commands.
6. Trigger the relevant gameplay event.
7. Confirm generated places use the expected theme.
8. Run validation commands.

## Naming content connection

Compat themes provide context.

They do not automatically guarantee that every generated name will be perfect.

For best results, compat may also need naming content such as:

- name tokens;
- name patterns;
- translations;
- style-specific theme words.

If a compat entry loads but generated names still feel generic, the next step is usually naming data improvement.

## Testing checklist

For a new compat pack, test:

1. Datapack loads without JSON warnings.
2. `/places debug compat summary` shows expected counts.
3. Exact lookup command matches each important id.
4. Boss kill creates or updates the expected place type.
5. Structure discovery creates expected first discovery.
6. Valuable block mining creates expected first discovery.
7. Dimension entry creates expected first discovery.
8. Biome theme influences generated names.
9. Mob theme influences battlefield or combat context.
10. Generated names display correctly in the World Journal.
11. Generated names display correctly in title overlay.
12. Server restart preserves created places.
13. Missing optional mods do not crash the game.
14. Fabric behavior works if Fabric is supported.
15. NeoForge behavior works if NeoForge is supported.

## Common mistakes

### Wrong folder name

The folder must be one of:

    boss_themes
    structure_themes
    biome_themes
    mob_themes
    block_themes
    dimension_themes

### Wrong path

Use:

    data/<namespace>/world_remembers/<registry_folder>/<file>.json

Not:

    assets/<namespace>/...
    data/<namespace>/world_remember/...
    data/living_legends/compat/...

### Missing required field

Each registry has required fields.

Examples:

- boss theme needs `entity` and `bossTheme`;
- structure theme needs `structure` and `structureTheme`;
- biome theme needs `biome` or `biomeTag`, plus `biomeTheme`;
- mob theme needs `entity` or `entityTag`, plus `mobTheme`;
- dimension theme needs `dimension` and `dimensionTheme`.

### Bad ids

Use full namespaced ids:

    minecraft:wither
    cataclysm:ender_guardian
    twilightforest:lich_tower

Do not use display names like:

    Ender Guardian
    Lich Tower

### Forgetting reload

After editing datapack JSON, reload server data:

    /reload

Or restart the world/server.

### Adding only one loader resource

If the compat is built into the mod, add it to both Fabric and NeoForge resources.

### Relying on code integration for simple data

If JSON can describe it, use JSON.

## Safe compat rule

A compat change is safe when:

1. it is data-driven when possible;
2. it uses exact namespaced ids;
3. it does not create mandatory dependencies accidentally;
4. it does not change storage schema;
5. it does not change `NameRecipe` format;
6. it does not break Fabric and NeoForge parity;
7. debug lookup commands confirm the entries;
8. selftest and validate pass.