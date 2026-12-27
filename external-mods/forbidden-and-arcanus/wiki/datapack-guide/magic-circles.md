# Magic Circles

{% hint style="info" %}
This page documents the **26.4.1+** format (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Magic Circles guide](../1.21.x/datapack-guide/magic-circles.md).
{% endhint %}

A magic circle consists of two rotating ring textures: an inner texture and an outer texture. Magic circles are displayed during [Hephaestus Forge](hephaestus-forge-rituals.md) rituals and at the Wand Desk.\
\
Magic Circles are configured using JSON files within a data pack at `data/<namespace>/forbidden_arcanus/magic_circle/<name>.json`.

| Name            | Description               | Value                                                                                                                                   | Required |
| --------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `inner_texture` | The inner ring sprite ID. | A resource location relative to `textures/entity/magic_circle/` (e.g. `"forbidden_arcanus:inner/union"`).                               | true     |
| `outer_texture` | The outer ring sprite ID. | A resource location relative to `textures/entity/magic_circle/` (e.g. `"forbidden_arcanus:outer/pure"`).                                | true     |

{% hint style="info" %}
Magic circle textures are stitched into the blocks texture atlas from `assets/<namespace>/textures/entity/magic_circle/<path>.png`. For example, `"forbidden_arcanus:inner/union"` resolves to `assets/forbidden_arcanus/textures/entity/magic_circle/inner/union.png`. Any custom textures placed under `textures/entity/magic_circle/` in a resource pack are stitched automatically.
{% endhint %}

### Built-in Types

Forbidden & Arcanus provides four built-in magic circles:

* `forbidden_arcanus:create_item`
* `forbidden_arcanus:upgrade_tier`
* `forbidden_arcanus:upgrade_final_tier`
* `forbidden_arcanus:wand_desk`

### Example JSON

The following JSON is used for `forbidden_arcanus:create_item`:

{% code lineNumbers="true" %}
```json
{
  "inner_texture": "forbidden_arcanus:inner/union",
  "outer_texture": "forbidden_arcanus:outer/pure"
}
```
{% endcode %}
