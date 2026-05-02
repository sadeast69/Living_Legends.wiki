# Name Generation and NameRecipe

This page explains how generated names work in **World Remembers: Living Legends**.

The naming system is built around `NameRecipe`.

A generated place name should be stable, but it should also be localizable. `NameRecipe` stores structured naming data so the client can resolve a generated place name in the player's current language.

## Why `NameRecipe` exists

Minecraft servers can have players using different client languages.

If a generated place name were stored only as plain text, it would be locked to the language used when the place was created.

`NameRecipe` avoids that problem.

Instead of storing only the final text, the mod stores:

- selected name style;
- selected pattern;
- selected token ids;
- requested token forms;
- seed;
- optional fallback resolved name.

The client can then resolve the name using its own translations.

## Important rule

Generated names should use `NameRecipe`.

Manual player names should stay literal.

Runtime names, such as pet names or named mob names, should be preserved as literal runtime tokens.

## Main classes

| Class | Purpose |
| --- | --- |
| `NameRecipe` | Stored generated-name recipe |
| `NameGenerator` | Main name generation logic |
| `NameContext` | Naming context built from place/cause data |
| `NameDataPack` | Set of patterns and tokens for a style |
| `NamePattern` | Translatable name pattern |
| `NamePatternSlot` | Required token slot inside a pattern |
| `NameToken` | Translatable naming token |
| `NameTokenForm` | Requested grammatical form for a token |
| `NameStyle` | Known name style ids |
| `NameStyleSelector` | Selects the style based on config |
| `RuntimeNameFormatter` | Sanitizes literal runtime names |
| `NameGenerationDiagnostics` | Diagnostics for generation/debug commands |
| `NameDataDiagnostics` | Diagnostics for name data quality |
| `BuiltInNameData` | Built-in base name data |
| `BuiltInNamePolishData` | Polished built-in name data |

## `NameRecipe` fields

`NameRecipe` stores:

| Field | Meaning |
| --- | --- |
| `styleId` | Name style id |
| `patternKey` | Translation key for the selected pattern |
| `selectedTokenIds` | Selected token ids or literal runtime tokens |
| `requestedTokenForms` | Requested token forms for each selected token |
| `seed` | Stable seed used by generation |
| `fallbackResolvedName` | Optional fallback text for legacy or recovery cases |

The current record shape is:

    NameRecipe(
      String styleId,
      String patternKey,
      List<String> selectedTokenIds,
      List<NameTokenForm> requestedTokenForms,
      long seed,
      String fallbackResolvedName
    )

Do not change this format casually.

If the format changes, saved worlds need a compatibility and migration plan.

## Built-in styles

The main public naming styles are:

| Style id | Tone |
| --- | --- |
| `vanilla_adventure` | Minecraft-like adventure tone |
| `neutral_server` | Clean multiplayer-server tone |
| `dark_fantasy` | Dark fantasy tone |
| `cozy_survival` | Warm survival tone |
| `epic_mythology` | Mythic and grand tone |
| `funny_community` | Light community-friendly tone |

Older or internal enum values may exist for compatibility, but the six styles above are the main polished style pools.

## Style selection

`NameStyleSelector` chooses a style based on config.

Supported selection modes:

| Mode | Behavior |
| --- | --- |
| `DEFAULT_ONLY` | Always use the default style |
| `RANDOM_ENABLED` | Randomly choose from enabled styles |
| `WEIGHTED` | Choose from enabled styles using configured weights |
| `PER_PLACE_TYPE` | Use configured per-place-type overrides |

A style selection change should affect new generated places only.

Existing places should not automatically rename themselves just because the config or style pools changed.

## Patterns

A `NamePattern` defines the shape of a generated name.

It stores:

| Field | Meaning |
| --- | --- |
| `id` | Pattern id |
| `translationKey` | Translation key used by the client |
| `supportedPlaceTypes` | Place types supported by this pattern |
| `supportedEnvironments` | Death-site environments supported by this pattern |
| `weight` | Selection weight |
| `slots` | Required token slots |
| `tags` | Pattern tags |
| `semanticRoot` | Semantic grouping to avoid repetitive combinations |
| `causeConstraints` | Cause-specific constraints |
| `forbiddenRoles` | Roles that should not be used with this pattern |

Patterns should be specific enough to fit the place type, but broad enough to avoid repetition.

## Pattern slots

A `NamePatternSlot` describes what kind of token a pattern needs.

It stores:

| Field | Meaning |
| --- | --- |
| `slotId` | Slot id |
| `requiredTag` | Required token tag |
| `requiredForm` | Required grammatical form |
| `forbiddenSemanticRoots` | Semantic roots that should be avoided in this slot |

Example idea:

    Pattern: "The {adjective} Grove"
    Slot: adjective
    Required token tag: forest
    Required form: adjective_neut or adjective_masc depending on language/pattern

The actual generated text comes from translations, not from hardcoded English strings.

## Tokens

A `NameToken` is a reusable naming piece.

It stores:

| Field | Meaning |
| --- | --- |
| `id` | Token id |
| `tags` | Token tags used by patterns |
| `weight` | Selection weight |
| `localizedForms` | Translation keys for token forms |
| `semanticRoot` | Root used to avoid repetitive combinations |
| `causeConstraints` | Optional cause-specific constraints |

Tokens should be reusable across patterns and styles.

## Token forms

`NameTokenForm` describes the requested form for a token.

Current forms:

| Form | Meaning |
| --- | --- |
| `BASE` | Base form |
| `GENITIVE` | Genitive form |
| `PLURAL` | Plural form |
| `ADJECTIVE_MASC` | Masculine adjective |
| `ADJECTIVE_FEM` | Feminine adjective |
| `ADJECTIVE_NEUT` | Neuter adjective |
| `ADJECTIVE_PLURAL` | Plural adjective |

These forms are especially important for languages where nouns and adjectives change depending on grammar.

## Runtime literal tokens

Runtime names are names that come from the world itself.

Examples:

- named pet name;
- named mob name.

These names should not be translated.

They are stored as literal tokens using the `literal:` prefix internally.

Important rules:

- preserve the player's/runtime name;
- sanitize unsafe formatting/control characters;
- do not decline or grammatically modify the runtime name;
- do not translate runtime names;
- do not lose Russian or non-English names.

Example logic:

    Pet named "Barsik"
      -> literal runtime token
      -> display as "Barsik"

Not:

    Barsik translated
    Barsik declined incorrectly
    generic "Named Wolf"

## Manual names

Manual names are player-provided names.

Manual names should:

- display literally;
- not be translated;
- survive place updates;
- survive regeneration unless a force action explicitly changes the name;
- take priority over generated names in display.

A manually renamed place should not be renamed by ordinary score updates or naming pool changes.

## Generated names

Generated names are created from:

- place type;
- death site environment;
- place cause;
- first discovery key;
- structure id;
- block id;
- entity id;
- boss id;
- dominant mob type;
- dominant passive mob type;
- dominant hostile mob type;
- portal type;
- dimension data;
- biome id;
- biome group;
- biome theme;
- runtime pet or named mob name where relevant;
- selected style.

The generator builds a `NameContext` and selects an appropriate pattern and tokens.

## `NameContext`

`NameContext` is the bridge between place data and naming data.

It can include:

| Field | Example |
| --- | --- |
| `placeType` | `BOSS_SITE` |
| `environment` | `SURFACE`, `CAVE`, `UNDERGROUND` |
| `causeType` | `BOSS_KILL`, `PET_DEATH` |
| `firstDiscoveryKey` | First discovery identifier |
| `structureId` | `minecraft:village_plains` |
| `blockId` | `minecraft:diamond_ore` |
| `entityId` | `minecraft:wither` |
| `bossId` | Boss identifier |
| `dominantMobType` | Dominant mob id |
| `dominantPassiveMobType` | Dominant passive mob id |
| `dominantHostileMobType` | Dominant hostile mob id |
| `portalType` | Portal type |
| `fromDimension` | Source dimension |
| `toDimension` | Target dimension |
| `biomeId` | Biome id |
| `dominantBiomeId` | Dominant biome id |
| `biomeGroup` | Resolved biome group |
| `biomeTheme` | Resolved biome theme |
| `petName` | Runtime pet name |
| `petType` | Pet type id |
| `namedMobName` | Runtime named mob name |
| `namedMobType` | Named mob type id |
| `style` | Selected style id |

When adding new naming behavior, prefer adding context cleanly instead of hardcoding special cases deep in the generator.

## Pet memorial names

Pet memorial names are special because they should preserve the pet name.

Expected behavior:

- tamed or owned named pet death creates `PET_MEMORIAL`;
- pet name is preserved as a literal runtime token;
- pet detection has priority over named mob detection;
- generated pattern can include the pet name;
- runtime name is not translated or grammatically changed.

Good result:

    Memorial name includes the real pet name.

Bad result:

    Pet becomes generic named mob memorial.
    Pet name disappears.
    Pet name is translated.
    Pet name is declined incorrectly.

## Named mob memorial names

Named mob memorials are for named non-pet mobs.

Expected behavior:

- named non-pet mob death creates `NAMED_MOB_MEMORIAL`;
- runtime name is preserved as a literal token;
- mob type can still influence theme or wording;
- pet deaths should not fall into this branch.

## First discovery names

First discovery names can use:

- discovery kind;
- structure id;
- block id;
- dimension id;
- boss id;
- biome or theme context.

Compat registry data can improve these names by giving modded content better themes.

## Boss site names

Boss site names can use:

- boss id;
- entity id;
- biome theme;
- cause type;
- compat boss theme.

When adding boss compat, prefer data-driven compat entries before adding hardcoded Java logic.

## Biome and theme influence

Name generation can use biome metadata such as:

- biome id;
- dominant biome id;
- biome group;
- biome theme;
- biome source.

This helps generated places feel connected to their environment.

Example:

    A battle in a swamp can receive different naming context than a battle in mountains.

## Fallback names

`fallbackResolvedName` exists for recovery and compatibility.

Normal generated names should prefer resolving through pattern and token translation keys.

Do not rely on fallback text as the primary naming system for new generated names.

## Legacy names

Legacy or older data may use fallback or legacy pattern keys.

When changing name systems, keep old worlds readable.

Do not break old saved places just because new naming data exists.

## Validation

The validator should accept valid generated recipes, including runtime memorial patterns and literal runtime tokens.

Important validation expectations:

- valid runtime pet memorial patterns should not warn;
- valid named mob memorial runtime patterns should not warn;
- manual names should not need generated recipe validation;
- missing or legacy recipes should degrade safely when possible.

Useful command:

    /places debug validate

## Debug commands

Useful naming commands:

    /places debug namebatch
    /places debug namecause
    /places debug nameaudit
    /places debug validate

Use these after changing:

- name patterns;
- token pools;
- translation keys;
- style weights;
- cause constraints;
- pet or named mob memorial naming;
- biome or compat naming behavior.

## Adding new naming content

When adding new patterns or tokens:

1. Pick the target style.
2. Pick the target place type or cause.
3. Add patterns with clear translation keys.
4. Add tokens with correct tags.
5. Add token forms needed by the patterns.
6. Add translations for `en_us`.
7. Add translations for `ru_ru`.
8. Run name debug commands.
9. Test generated names in-game.
10. Confirm existing saved places are not renamed unexpectedly.

## Pattern quality checklist

A good pattern should:

- fit the supported place type;
- support the required token forms;
- not produce awkward grammar;
- have enough token variety;
- avoid repetitive semantic roots;
- work in both English and Russian;
- avoid jokes in serious styles;
- avoid dark wording in cozy styles;
- respect cause constraints.

## Token quality checklist

A good token should:

- have a stable id;
- have useful tags;
- have reasonable weight;
- provide all forms required by patterns;
- avoid duplicate meanings unless intentional;
- have translations in supported languages;
- avoid language-specific grammar hacks in Java.

## Translation checklist

When adding or changing name translations, check:

- `en_us`;
- `ru_ru`;
- all token forms used by the pattern;
- punctuation;
- capitalization;
- placeholders;
- runtime literal name placement;
- long name wrapping in World Journal;
- title overlay readability.

## What not to do

Do not:

- store generated names only as plain strings;
- translate manual names;
- translate runtime pet or named mob names;
- change `NameRecipe` shape without migration;
- rename existing places as a side effect of config changes;
- make client-only code responsible for choosing final names;
- add style-specific hacks into unrelated systems;
- make valid runtime patterns fail validation.

## Testing checklist

After changing name generation, test:

1. New death site name generation.
2. New battlefield name generation.
3. New boss site name generation.
4. New first discovery name generation.
5. Named tamed pet memorial with a custom name.
6. Named non-pet mob memorial with a custom name.
7. Manual rename.
8. Existing place update after manual rename.
9. Client language switch if possible.
10. World Journal display.
11. Title overlay display.
12. Chat notification display.
13. `/places debug namebatch`.
14. `/places debug namecause`.
15. `/places debug nameaudit`.
16. `/places debug validate`.

## Safe extension rule

If a change only adds more naming variety, it should usually touch data, patterns, tokens, translations, or config.

If a change alters how recipes are stored or resolved, treat it as a storage compatibility change.