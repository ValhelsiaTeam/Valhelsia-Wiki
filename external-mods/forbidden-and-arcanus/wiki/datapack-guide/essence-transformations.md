# Essence Transformations

{% hint style="info" %}
This page documents the **26.4.1+** format (F&A 2.9.0+). Essence transformations were introduced in 26.x for the [Essence Cauldron](../blocks/essence-cauldron.md).
{% endhint %}

Essence Transformations are custom Minecraft recipes executed by dropping items into a filled [Essence Cauldron](../blocks/essence-cauldron.md).\
\
Essence Transformation recipes are configured using JSON files within a data pack at `data/<namespace>/recipe/<name>.json`.

| Name      | Description                                   | Value                                                                                                         | Required |
| --------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------- |
| `type`    | The recipe serializer type.                   | `"forbidden_arcanus:essence_transform"`                                                                       | true     |
| `input`   | The item(s) dropped into the cauldron.        | A Minecraft [ingredient](https://minecraft.wiki/w/Ingredient).                                                | true     |
| `essence` | The essence type and amount consumed.         | An [Essence Value](essence-transformations.md#essence-value) object.                                          | true     |
| `result`  | The transformed item stack produced.          | An item stack template (e.g. `{ "id": "forbidden_arcanus:aurum_sapling" }`, optionally with `count` and `components`). | true     |

### Example JSON

The following JSON defines the **Aurum Sapling** transformation (`data/forbidden_arcanus/recipe/essence_transform/aurum_sapling.json`):

{% code lineNumbers="true" %}
```json
{
  "type": "forbidden_arcanus:essence_transform",
  "essence": {
    "type": "aureal",
    "amount": 58
  },
  "input": "#forbidden_arcanus:essence_transform/aurum_sapling_ingredient",
  "result": {
    "id": "forbidden_arcanus:aurum_sapling"
  }
}
```
{% endcode %}

### Essence Value

| Name     | Description                         | Value                                                                | Required |
| -------- | ----------------------------------- | -------------------------------------------------------------------- | -------- |
| `type`   | The required essence type.          | One of `"aureal"`, `"ectoplasm"`, `"blood"`, or `"experience"`.      | true     |
| `amount` | The amount of essence consumed.     | A non-negative integer (`<= 3000`, the cauldron's max capacity).     | true     |
