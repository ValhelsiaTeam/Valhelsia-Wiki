# Clibano Molten Materials

{% hint style="info" %}
This page documents the **26.4.1+** format (F&A 2.9.0+). Molten material types were introduced in 26.x as part of the Clibano rework.
{% endhint %}

The Clibano melts items into internal **Molten Materials**, which can either be cast directly back into their base item or combined into alloys via alloying recipes.\
\
Molten material types are configured using JSON files within a data pack at `data/<namespace>/forbidden_arcanus/molten_material_type/<name>.json`.

{% hint style="warning" %}
Molten material types are loaded as a world registry and are not reloadable with `/reload` — rejoin or restart the world to apply changes.
{% endhint %}

| Name         | Description                                                                                                                   | Value                                                                                                         | Required |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------- |
| `result`     | The item produced when casting directly from this molten material. Also determines the icon and display name in the Clibano UI. | An item stack template (e.g. `{ "id": "minecraft:iron_ingot" }`, optionally with `count` and `components`).   | true     |
| `max_amount` | The maximum amount of this molten material the Clibano can store.                                                             | A positive integer. Built-in materials use `2304` (`256` items).                                              | true     |

{% hint style="info" %}
**Unit Scale:** `9` units equal `1` full item/ingot (1 unit = 1/9 of an item, shown as residue in the Clibano tooltip). Casting directly from a molten material slot consumes `9` units every `20` ticks to produce `result`. For clean capacity tooltips (`max_amount / 9`), use a multiple of `9` for `max_amount`.
{% endhint %}

### Example JSON

The following JSON defines the **Iron** molten material (`data/forbidden_arcanus/forbidden_arcanus/molten_material_type/iron.json`):

{% code lineNumbers="true" %}
```json
{
  "max_amount": 2304,
  "result": {
    "id": "minecraft:iron_ingot"
  }
}
```
{% endcode %}

### Built-in Molten Material Types

Forbidden & Arcanus provides 11 built-in molten material types:

* `forbidden_arcanus:arcane_crystal` (casts to `forbidden_arcanus:arcane_crystal_dust`)
* `forbidden_arcanus:asterite` (casts to `forbidden_arcanus:asterite_ingot`)
* `forbidden_arcanus:coal` (casts to `minecraft:coal`)
* `forbidden_arcanus:copper` (casts to `minecraft:copper_ingot`)
* `forbidden_arcanus:diamond` (casts to `minecraft:diamond`)
* `forbidden_arcanus:emerald` (casts to `minecraft:emerald`)
* `forbidden_arcanus:gold` (casts to `minecraft:gold_ingot`)
* `forbidden_arcanus:iron` (casts to `minecraft:iron_ingot`)
* `forbidden_arcanus:lapis_lazuli` (casts to `minecraft:lapis_lazuli`)
* `forbidden_arcanus:netherite` (casts to `minecraft:netherite_scrap`)
* `forbidden_arcanus:rune` (casts to `forbidden_arcanus:rune`)

### Molten Material Object

Clibano melting and alloying recipes reference molten materials using a **Molten Material** object:

| Name     | Description                                                                   | Value                                                                      | Required |
| -------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------- |
| `type`   | The molten material type.                                                     | A molten material type ID (e.g. `"forbidden_arcanus:iron"`).               | true     |
| `amount` | The amount produced or required (where `9` = 1 item). Must be `<= max_amount`. | A non-negative integer.                                                    | true     |

### Clibano Melting Recipes

To melt items into a molten material, add a `forbidden_arcanus:clibano_melting` recipe under `data/<namespace>/recipe/<name>.json`.

| Name           | Description                                                                                                              | Value                                                                             | Required |
| -------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | -------- |
| `type`         | The recipe serializer type.                                                                                              | `"forbidden_arcanus:clibano_melting"`                                             | true     |
| `ingredient`   | The item(s) to melt.                                                                                                     | A Minecraft [ingredient](https://minecraft.wiki/w/Ingredient).                    | true     |
| `result`       | The molten material and amount produced.                                                                                 | A [Molten Material](clibano-molten-materials.md#molten-material-object) object.   | true     |
| `cooking_time` | Base melting duration in ticks under normal fire (`1.0x`). Automatically sped up by Soul Fire (`1.5x`) and Enchanted Fire (`2.5x`). | A positive integer. Defaults to `100`.                                            | false    |
| `enhancers`    | Required [Enhancers](enhancers.md) that must be installed in the Clibano.                                                | A single enhancer ID (or inline definition) or a list of them. Defaults to empty. | false    |

{% hint style="info" %}
If multiple melting recipes match the same input item, the Clibano prioritizes the matching recipe that requires the most enhancers.
{% endhint %}

Example (`data/forbidden_arcanus/recipe/clibano/melting/iron_from_melting_raw_iron.json`):

{% code lineNumbers="true" %}
```json
{
  "type": "forbidden_arcanus:clibano_melting",
  "cooking_time": 100,
  "ingredient": "#c:raw_materials/iron",
  "result": {
    "type": "forbidden_arcanus:iron",
    "amount": 9
  }
}
```
{% endcode %}

### Clibano Alloying Recipes

To combine stored molten materials into an alloy item, add a `forbidden_arcanus:clibano_alloying` recipe under `data/<namespace>/recipe/<name>.json`.

| Name                 | Description                                                                          | Value                                                                                                         | Required |
| -------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- | -------- |
| `type`               | The recipe serializer type.                                                          | `"forbidden_arcanus:clibano_alloying"`                                                                        | true     |
| `required_materials` | The molten materials consumed to cast one alloy item.                                | A list of [Molten Material](clibano-molten-materials.md#molten-material-object) objects.                      | true     |
| `result`             | The resulting alloy item stack.                                                      | An item stack template (e.g. `{ "id": "forbidden_arcanus:deorum_ingot" }`, optionally with `count` and `components`). | true     |
| `duration`           | Casting duration in ticks.                                                           | A positive integer.                                                                                           | true     |
| `enhancers`          | Required [Enhancers](enhancers.md) that must be installed in the Clibano.            | A single enhancer ID (or inline definition) or a list of them. Defaults to empty.                             | false    |

Example (`data/forbidden_arcanus/recipe/clibano/alloying/deorum_ingot.json`):

{% code lineNumbers="true" %}
```json
{
  "type": "forbidden_arcanus:clibano_alloying",
  "duration": 100,
  "required_materials": [
    {
      "type": "forbidden_arcanus:gold",
      "amount": 18
    },
    {
      "type": "forbidden_arcanus:arcane_crystal",
      "amount": 36
    }
  ],
  "result": {
    "id": "forbidden_arcanus:deorum_ingot"
  }
}
```
{% endcode %}
