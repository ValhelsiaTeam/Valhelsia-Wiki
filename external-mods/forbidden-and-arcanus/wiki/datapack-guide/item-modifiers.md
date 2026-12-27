# Item Modifiers

{% hint style="info" %}
This page documents the **26.4.1+** format (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Item Modifiers guide](../1.21.x/datapack-guide/item-modifiers.md).
{% endhint %}

Item Modifiers add special abilities and custom tooltip styling to tools, armor, and other items. An item can hold at most one modifier at a time via the `forbidden_arcanus:modifier` data component.\
\
Item Modifiers are configured using JSON files within a data pack at `data/<namespace>/forbidden_arcanus/item_modifier/<name>.json`.

| Name                        | Description                                                                                                                | Value                                                                                              | Required |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------- |
| `predicate`                 | Determines which items the modifier can be applied to.                                                                     | A Minecraft [item predicate](https://minecraft.wiki/w/Predicate#Item\_predicate).                  | true     |
| `incompatible_items`        | Excludes specific items even if they match `predicate`.                                                                    | An item ID, a list of item IDs, or an item tag. Defaults to empty.                                 | false    |
| `incompatible_enchantments` | Enchantments incompatible with this modifier (prevents applying either to an item that already has the other).             | An enchantment ID, a list of enchantment IDs, or an enchantment tag. Defaults to empty.            | false    |
| `effects`                   | The gameplay effects granted by the modifier.                                                                              | A list of [Modifier Effects](item-modifiers.md#modifier-effects). Defaults to `[]`.                | false    |
| `display`                   | Controls the modifier's name prefix and optional custom tooltip style.                                                     | A [Display Settings](item-modifiers.md#display-settings) object.                                   | true     |

### Example JSON

The following JSON is used for the **Aquatic** item modifier (`data/forbidden_arcanus/forbidden_arcanus/item_modifier/aquatic.json`):

{% code lineNumbers="true" %}
```json
{
  "display": {
    "name": {
      "translate": "modifier.forbidden_arcanus.aquatic"
    },
    "texture": "forbidden_arcanus:aquatic/aquatic"
  },
  "effects": [
    {
      "type": "forbidden_arcanus:periodic_heal",
      "amount": 2.0,
      "interval_ticks": 100,
      "required_eye_fluid": "#c:water",
      "slots": "head"
    },
    {
      "type": "forbidden_arcanus:fluid_mining_speed",
      "fluid": "#c:water",
      "slots": "head"
    }
  ],
  "incompatible_enchantments": "#forbidden_arcanus:modifier/aquatic_incompatible",
  "incompatible_items": "#forbidden_arcanus:modifier/aquatic_incompatible",
  "predicate": {
    "items": "#minecraft:head_armor"
  }
}
```
{% endcode %}

### Display Settings

| Name      | Description                                                                                                                                                                     | Value                                                                                   | Required |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------- |
| `name`    | The prefix added to the item's display name (and shown in the tooltip if the item has a custom name).                                                                           | A [text component](https://minecraft.wiki/w/Text\_component\_format).                   | true     |
| `texture` | Custom tooltip style identifier (references `tooltip/<path>_background` and `tooltip/<path>_frame` GUI sprites, e.g. `"forbidden_arcanus:eternal/eternal"`). Omit for default. | A resource location.                                                                    | false    |

### Modifier Effects

Modifier effects are data-driven and can be combined freely in the `effects` list. The following effect types are built in:

* `forbidden_arcanus:unbreakable`
* `forbidden_arcanus:auto_smelt`
* `forbidden_arcanus:keep_on_death`
* `forbidden_arcanus:area_mining`
* `forbidden_arcanus:item_magnet`
* `forbidden_arcanus:periodic_heal`
* `forbidden_arcanus:fluid_mining_speed`

#### Unbreakable

Makes the item unbreakable and prevents durability loss.

| Name   | Description      | Value                              | Required |
| ------ | ---------------- | ---------------------------------- | -------- |
| `type` | The effect type. | `"forbidden_arcanus:unbreakable"`  | true     |

#### Auto Smelt

Automatically smelts block drops harvested using the item.

| Name   | Description      | Value                             | Required |
| ------ | ---------------- | --------------------------------- | -------- |
| `type` | The effect type. | `"forbidden_arcanus:auto_smelt"`  | true     |

#### Keep on Death

Keeps the item in the player's inventory upon death.

| Name   | Description      | Value                                | Required |
| ------ | ---------------- | ------------------------------------ | -------- |
| `type` | The effect type. | `"forbidden_arcanus:keep_on_death"`  | true     |

#### Area Mining

Breaks surrounding blocks in a `(2 * radius + 1) × (2 * radius + 1)` plane perpendicular to the mined block face when held in the main hand.

| Name                    | Description                                                                      | Value                                          | Required |
| ----------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------- | -------- |
| `type`                  | The effect type.                                                                 | `"forbidden_arcanus:area_mining"`              | true     |
| `radius`                | Mining radius around the center block (`1` = 3×3, `2` = 5×5, `3` = 7×7).         | An integer from `1` to `3`.                    | true     |
| `match_same_block`      | If `true`, only mines neighboring blocks that match the center block's type.     | A boolean. Defaults to `true`.                 | false    |
| `disable_when_sneaking` | If `true`, area mining is disabled while the player is sneaking.                 | A boolean. Defaults to `true`.                 | false    |

#### Item Magnet

Pulls nearby dropped items to the player while the item is equipped in a matching slot (and not broken).

| Name                    | Description                                                              | Value                                                            | Required |
| ----------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------- | -------- |
| `type`                  | The effect type.                                                         | `"forbidden_arcanus:item_magnet"`                                | true     |
| `slots`                 | Equipment slot group where the item must be equipped to trigger.         | An equipment slot group (e.g. `"any"`, `"hand"`, `"feet"`, `"armor"`). | true     |
| `horizontal_range`      | Horizontal radius added around the player's bounding box (in blocks).    | A double from `0.0` to `32.0`.                                   | true     |
| `vertical_range`        | Vertical radius added around the player's bounding box (in blocks).      | A double from `0.0` to `32.0`.                                   | true     |
| `disable_when_sneaking` | If `true`, item attraction is paused while the player is sneaking.       | A boolean. Defaults to `true`.                                   | false    |

#### Periodic Heal

Periodically heals the player while the item is equipped in a matching slot (and not broken).

| Name                 | Description                                                                        | Value                                                                  | Required |
| -------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------- |
| `type`               | The effect type.                                                                   | `"forbidden_arcanus:periodic_heal"`                                    | true     |
| `slots`              | Equipment slot group where the item must be equipped to trigger.                   | An equipment slot group (e.g. `"head"`, `"chest"`, `"armor"`, `"any"`). | true     |
| `amount`             | Amount of health restored per trigger (`2.0` = 1 heart).                           | A positive float (`> 0.0`).                                            | true     |
| `interval_ticks`     | Interval between heals, in ticks (`20` ticks = 1 second).                          | A positive integer (`>= 1`).                                           | true     |
| `required_eye_fluid` | If specified, healing only triggers while the player's eyes are in this fluid tag. | A hashed fluid tag (e.g. `"#c:water"`).                                | false    |

#### Fluid Mining Speed

Removes fluid and/or airborne mining speed penalties and optionally multiplies mining speed while the player's eyes are submerged in a matching fluid and the item is equipped in a matching slot (and not broken).

| Name                       | Description                                                                   | Value                                                                  | Required |
| -------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------- |
| `type`                     | The effect type.                                                              | `"forbidden_arcanus:fluid_mining_speed"`                               | true     |
| `slots`                    | Equipment slot group where the item must be equipped to trigger.              | An equipment slot group (e.g. `"head"`, `"armor"`, `"any"`).           | true     |
| `fluid`                    | Fluid tag the player's eyes must be submerged in for the effect to apply.     | A hashed fluid tag (e.g. `"#c:water"`).                                | true     |
| `ignore_submerged_penalty` | If `true`, negates the submerged mining speed penalty.                        | A boolean. Defaults to `true`.                                         | false    |
| `ignore_airborne_penalty`  | If `true`, negates the not-on-ground mining speed penalty while submerged.    | A boolean. Defaults to `true`.                                         | false    |
| `speed_multiplier`         | Additional mining speed multiplier applied while active.                      | A positive float (`> 0.0`). Defaults to `1.0`.                         | false    |

### Applying a Modifier (Smithing Recipe)

To make a custom item modifier obtainable in a Smithing Table, add a `forbidden_arcanus:apply_modifier` recipe under `data/<namespace>/recipe/<name>.json`. Valid base items are derived automatically from the modifier's `predicate`, `incompatible_items`, and `incompatible_enchantments`.

| Name       | Description                                            | Value                                  | Required |
| ---------- | ------------------------------------------------------ | -------------------------------------- | -------- |
| `type`     | The recipe serializer type.                            | `"forbidden_arcanus:apply_modifier"`   | true     |
| `template` | The smithing template ingredient.                      | An ingredient.                         | true     |
| `addition` | The addition item consumed to apply the modifier.      | An ingredient.                         | true     |
| `modifier` | The item modifier to apply to the base item.           | An item modifier ID.                   | true     |

Example (`data/forbidden_arcanus/recipe/apply_modifier/eternal.json`):

{% code lineNumbers="true" %}
```json
{
  "type": "forbidden_arcanus:apply_modifier",
  "addition": "forbidden_arcanus:eternal_stella",
  "modifier": "forbidden_arcanus:eternal",
  "template": "forbidden_arcanus:item_modifier_smithing_template"
}
```
{% endcode %}
