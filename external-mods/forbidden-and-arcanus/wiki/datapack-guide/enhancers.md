# Enhancers

{% hint style="info" %} This page documents the **26.4.1+** format (F&A 2.9.0+). For Minecraft 1.21.x, see
the [1.21.x Enhancers guide](../1.21.x/datapack-guide/enhancers.md). {% endhint %}

Enhancers are special catalysts that unlock recipes or modify the behavior of the Hephaestus Forge and the Clibano.\
\
Enhancer definitions are configured using JSON files within a data pack at
`data/<namespace>/forbidden_arcanus/enhancer/definition/<name>.json`. Any item can act as an enhancer by giving it the
`forbidden_arcanus:enhancer` data component pointing to an enhancer definition ID.

| Name           | Description                                                                                         | Value                                                                                                                                                  | Required |
|----------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| `description`  | The description shown in the item tooltip, grouped by target. May be `{}` if no tooltip is desired. | A map with [Enhancer Targets](enhancers.md#enhancer-target) as keys and [text components](https://minecraft.wiki/w/Text\_component\_format) as values. | true     |
| `display_item` | The item used to represent this enhancer in UIs (such as recipe viewers and Clibano slot tooltips). | An item ID (e.g. `"forbidden_arcanus:crimson_stone"`).                                                                                                 | true     |
| `effects`      | The effects applied by the enhancer. May be `[]` if only used as a ritual or recipe requirement.    | A list of [Enhancer Effects](enhancers.md#enhancer-effects).                                                                                           | true     |

### Example JSON

The following JSON is used for the **Crimson Stone** enhancer
(`data/forbidden_arcanus/forbidden_arcanus/enhancer/definition/crimson_stone.json`):

{% code lineNumbers="true" %}

```json
{
  "description": {
    "clibano": {
      "translate": "item.forbidden_arcanus.enhancer.crimson_stone.clibano"
    },
    "hephaestus_forge": {
      "translate": "item.forbidden_arcanus.enhancer.crimson_stone.hephaestus_forge"
    }
  },
  "display_item": "forbidden_arcanus:crimson_stone",
  "effects": [
    {
      "type": "forbidden_arcanus:modify_required_essence",
      "essence_type": "ectoplasm",
      "operation": "multiply",
      "value": 0.5
    },
    {
      "type": "forbidden_arcanus:modify_ectoplasm_duration",
      "operation": "multiply",
      "value": 1.3
    }
  ]
}
```

{% endcode %}

### Enhancer Target

Enhancer targets are used as keys in `description` to group tooltip lines by block. There are two valid targets:

* `hephaestus_forge`
* `clibano`

### Enhancer Effects

Enhancer effects determine what an enhancer does when installed. The following effect types are built in:

* `forbidden_arcanus:modify_required_essence`
* `forbidden_arcanus:modify_ectoplasm_duration`
* `forbidden_arcanus:replace_enhancer`
* `forbidden_arcanus:conditional`

{% hint style="info" %} All effects, loot conditions, and context-aware number providers are validated on data pack load
against the enhancer loot context, which provides `minecraft:origin` (required, block center) and optional
`minecraft:block_state` and `minecraft:block_entity` parameters. Conditions or number providers that require other
parameters (such as `this_entity`) will fail validation. {% endhint %}

#### Modify Required Essence

Modifies the required essence amount of a Hephaestus Forge ritual. The final essence cost cannot drop below `0`.

Used by: Hephaestus Forge

| Name           | Description                               | Value                                                                                                                                                          | Required |
|----------------|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| `type`         | The effect type.                          | `"forbidden_arcanus:modify_required_essence"`                                                                                                                  | true     |
| `essence_type` | The essence type(s) to modify.            | `"all"`, a single essence type (`"aureal"`, `"ectoplasm"`, `"blood"`, `"experience"`), or a non-empty list of essence types.                                   | true     |
| `operation`    | How to apply `value` to the essence cost. | An [Int Modifier](enhancers.md#int-modifier) operation: `"add"`, `"multiply"`, or `"set"`.                                                                     | true     |
| `value`        | The amount or multiplier to apply.        | For `add`/`set`: an int or context-aware int provider. For `multiply`: a float or context-aware float provider. See [Int Modifier](enhancers.md#int-modifier). | true     |

#### Modify Ectoplasm Duration

Modifies how long ectoplasm lasts in the Clibano. The final duration is clamped to at least `1` tick.

Used by: Clibano

| Name        | Description                           | Value                                                                                                                                                          | Required |
|-------------|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| `type`      | The effect type.                      | `"forbidden_arcanus:modify_ectoplasm_duration"`                                                                                                                | true     |
| `operation` | How to apply `value` to the duration. | An [Int Modifier](enhancers.md#int-modifier) operation: `"add"`, `"multiply"`, or `"set"`.                                                                     | true     |
| `value`     | The amount or multiplier to apply.    | For `add`/`set`: an int or context-aware int provider. For `multiply`: a float or context-aware float provider. See [Int Modifier](enhancers.md#int-modifier). | true     |

#### Replace Enhancer

Replaces or consumes the enhancer in its slot after a Hephaestus Forge ritual completes. Only the first resolved
`replace_enhancer` effect on an enhancer is applied. If the replacement item cannot stay in the enhancer slot (for
example, it is not an enhancer or a duplicate enhancer is already installed), the slot is emptied and the replacement
item is dropped.

Used by: Hephaestus Forge

| Name          | Description                                                                      | Value                                                                                                                  | Required |
|---------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|----------|
| `type`        | The effect type.                                                                 | `"forbidden_arcanus:replace_enhancer"`                                                                                 | true     |
| `replacement` | The item stack to place in the enhancer slot. Omit to consume the enhancer item. | An item stack template (e.g. `{ "id": "forbidden_arcanus:crimson_stone" }`, optionally with `count` and `components`). | false    |

Example (from **Soul Crimson Stone**):

{% code lineNumbers="true" %}

```json
{
  "type": "forbidden_arcanus:replace_enhancer",
  "replacement": {
    "id": "forbidden_arcanus:crimson_stone"
  }
}
```

{% endcode %}

#### Conditional

Wraps another enhancer effect so that it only applies when a
Minecraft [loot predicate](https://minecraft.wiki/w/Predicate) succeeds in the enhancer loot context.

| Name           | Description                                              | Value                                                                                             | Required |
|----------------|----------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------|
| `type`         | The effect type.                                         | `"forbidden_arcanus:conditional"`                                                                 | true     |
| `requirements` | The condition that must pass for `effect` to be active.  | A Minecraft [loot predicate](https://minecraft.wiki/w/Predicate) (inline object or predicate ID). | true     |
| `effect`       | The enhancer effect to apply when `requirements` passes. | Any [Enhancer Effect](enhancers.md#enhancer-effects).                                             | true     |

Example:

{% code lineNumbers="true" %}

```json
{
  "type": "forbidden_arcanus:conditional",
  "requirements": {
    "type": "minecraft:weather_check",
    "thundering": true
  },
  "effect": {
    "type": "forbidden_arcanus:modify_required_essence",
    "essence_type": "aureal",
    "operation": "multiply",
    "value": 0.5
  }
}
```

{% endcode %}

### Int Modifier

Both `modify_required_essence` and `modify_ectoplasm_duration` use an **Int Modifier**, consisting of an `operation` and
a `value`:

| Operation  | `value` Type                                     | Behavior                                                                              |
|------------|--------------------------------------------------|---------------------------------------------------------------------------------------|
| `add`      | Integer, or Minecraft context-aware int provider | Adds `value` to the current amount (can be negative to subtract).                     |
| `multiply` | Float, or Minecraft context-aware float provider | Multiplies the current amount by `max(0.0, value)` and rounds to the nearest integer. |
| `set`      | Integer, or Minecraft context-aware int provider | Overrides the current amount with `max(0, value)`.                                    |

When multiple modifiers apply to the same value, they are always evaluated in operation order: **`add` → `multiply` →
`set`**.

Because `value` accepts Minecraft context-aware number providers, it does not have to be a static constant—for example,
the built-in **Crescent Moon** enhancer uses `minecraft:conditional` and `minecraft:environment_attribute`
(`minecraft:visual/moon_phase` and `minecraft:visual/moon_angle`) to dynamically scale its `aureal` cost multiplier
based on the current moon phase.
