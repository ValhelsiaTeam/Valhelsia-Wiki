# Hephaestus Forge Rituals

{% hint style="info" %}
This page documents the **26.4.1+** format (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Hephaestus Forge Rituals guide](../1.21.x/datapack-guide/hephaestus-forge-rituals.md).
{% endhint %}

Rituals are special crafting recipes executed at the [Hephaestus Forge](../blocks/hephaestus-forge/) multiblock. They use a custom data pack registry rather than Minecraft's vanilla recipe system.\
\
Rituals are configured using JSON files within a data pack at `data/<namespace>/forbidden_arcanus/hephaestus_forge/ritual/<name>.json`.

{% hint style="warning" %}
Rituals are loaded as a world registry and are not reloadable with `/reload` — rejoin or restart the world to apply changes.
{% endhint %}

| Name               | Description                                                                                             | Value                                                                               | Required |
| ------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------- |
| `inputs`           | The items placed on the surrounding pedestals.                                                          | An array of 1 to 8 [Ritual Inputs](hephaestus-forge-rituals.md#ritual-input).       | true     |
| `main_ingredient`  | The item placed in the main slot of the Forge.                                                          | A Minecraft [ingredient](https://minecraft.wiki/w/Ingredient).                      | true     |
| `result`           | The outcome of the ritual.                                                                              | A [Ritual Result](hephaestus-forge-rituals.md#ritual-result).                       | true     |
| `essences`         | The required essence amounts (before enhancer modifiers).                                               | An [Essences Definition](hephaestus-forge-rituals.md#essences-definition).          | true     |
| `forge_tier`       | The required Forge tier (`1`–`5`).                                                                      | An integer (`1`–`5`) or string (`"1"`–`"5"`). Defaults to `1`.                      | false    |
| `match_tier_exact` | If `true`, the Forge tier must exactly match `forge_tier` instead of being at least `forge_tier`.       | A boolean. Defaults to `false`.                                                     | false    |
| `enhancers`        | The required [Enhancers](enhancers.md) for the ritual. All listed enhancers must be installed.          | A single enhancer ID (or inline definition) or a list of them. Defaults to empty.   | false    |
| `magic_circle`     | The [Magic Circle](magic-circles.md) displayed while the ritual is active.                              | A magic circle ID or inline magic circle definition.                                | true     |
| `duration`         | The duration the ritual takes to complete, in ticks.                                                    | A positive integer. Defaults to `500`.                                              | false    |

{% hint style="info" %}
If multiple rituals match the same items, the Forge prioritizes the matching ritual that requires the most enhancers.
{% endhint %}

### Example JSON

The following JSON file defines the **Terrastomp Prism** ritual. More examples can be found on [GitHub](https://github.com/stal111/Forbidden-Arcanus/tree/26.x/neoforge/src/generated/resources/data/forbidden_arcanus/forbidden_arcanus/hephaestus_forge/ritual).

{% code lineNumbers="true" %}
```json
{
  "enhancers": "forbidden_arcanus:elementarium",
  "essences": {
    "aureal": 300,
    "blood": 1500,
    "ectoplasm": 9
  },
  "forge_tier": 2,
  "inputs": [
    {
      "amount": 2,
      "ingredient": "minecraft:flint"
    },
    {
      "amount": 2,
      "ingredient": "minecraft:dripstone_block"
    },
    {
      "amount": 2,
      "ingredient": "minecraft:pointed_dripstone"
    }
  ],
  "magic_circle": "forbidden_arcanus:create_item",
  "main_ingredient": "minecraft:diamond_block",
  "result": {
    "type": "forbidden_arcanus:create_item",
    "result_item": {
      "id": "forbidden_arcanus:terrastomp_prism"
    }
  }
}
```
{% endcode %}

### Ritual Input

| Name         | Description                                                              | Value                                                          | Required |
| ------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------- | -------- |
| `ingredient` | An acceptable item ingredient (e.g. `"minecraft:flint"`, `"#c:ingots/gold"`, or a list of item IDs). | A Minecraft [ingredient](https://minecraft.wiki/w/Ingredient). | true     |
| `amount`     | The number of items on pedestals that must match this ingredient.        | A positive integer. Defaults to `1`.                           | false    |

### Ritual Result

The ritual result determines the outcome of the ritual. There are three built-in types:

* `forbidden_arcanus:create_item`
* `forbidden_arcanus:upgrade_tier`
* `forbidden_arcanus:transmute_input`

#### Create Item

Places the `result_item` in the main slot of the Forge.

| Name          | Description            | Value                                                                                                       | Required |
| ------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------- | -------- |
| `type`        | The result type.       | `"forbidden_arcanus:create_item"`                                                                           | true     |
| `result_item` | The result item stack. | An item stack template (e.g. `{ "id": "forbidden_arcanus:terrastomp_prism" }`, optionally with `count` and `components`). | true     |

#### Upgrade Tier

Upgrades the Forge to the specified `result_tier` and strikes lightning at the Forge.

| Name          | Description                      | Value                                            | Required |
| ------------- | -------------------------------- | ------------------------------------------------ | -------- |
| `type`        | The result type.                 | `"forbidden_arcanus:upgrade_tier"`               | true     |
| `result_tier` | The Forge tier to set (`1`–`5`). | An integer (`1`–`5`) or string (`"1"`–`"5"`).    | true     |

Example:

{% code lineNumbers="true" %}
```json
{
  "type": "forbidden_arcanus:upgrade_tier",
  "result_tier": 2
}
```
{% endcode %}

#### Transmute Input

Creates `result_item` while preserving data components (such as enchantments and item modifiers) from the `main_ingredient` stack.

| Name          | Description                      | Value                                                                                                  | Required |
| ------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------ | -------- |
| `type`        | The result type.                 | `"forbidden_arcanus:transmute_input"`                                                                  | true     |
| `result_item` | The target item stack template.  | An item stack template (e.g. `{ "id": "forbidden_arcanus:tyr_helmet" }`, optionally with `count` and `components`). | true     |

### Essences Definition

| Name         | Description                  | Value                                   | Required |
| ------------ | ---------------------------- | --------------------------------------- | -------- |
| `aureal`     | The amount of Aureal.        | A non-negative integer. Defaults to `0`. | false    |
| `ectoplasm`  | The amount of Ectoplasm.     | A non-negative integer. Defaults to `0`. | false    |
| `blood`      | The amount of Blood.         | A non-negative integer. Defaults to `0`. | false    |
| `experience` | The amount of Experience.    | A non-negative integer. Defaults to `0`. | false    |
