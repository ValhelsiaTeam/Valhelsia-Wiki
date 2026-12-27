---
description: >-
  Learn where to find all ores, Darkstone, Meteorites, and natural world
  generation in Forbidden & Arcanus.
---

# Ores & Worldgen

All Forbidden & Arcanus ores, **Darkstone**, and **Meteorites** generate across all **Overworld** biomes.

### Summary

| Block / Feature                                     | Y-Level Range                                 | Distribution                                           | Min Pickaxe | Drops (without Silk Touch)                       |
| --------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------ | ----------- | ------------------------------------------------ |
| [Arcane Crystal Ore](ores.md#arcane-crystal-ore)    | `-40` to `14` (peaks at `-13`)                | `3` veins/chunk (up to `5` blocks)                     | Iron        | `1` Arcane Crystal *(Fortune applies)*           |
| [Runic Stone](ores.md#runic-stone)                  | `-64` to `2` (denser from `-64` to `-20`)     | `3` upper + `5` lower veins/chunk (`5`–`7` blocks)     | Diamond     | `1` Rune *(Fortune applies)*                     |
| [Stella Arcanum](ores.md#stella-arcanum)            | `-44` to `42`                                 | `2` veins/chunk (up to `3` blocks)                     | Diamond     | `1` Stellarite Piece *(explodes without Silk Touch)* |
| [Darkstone](ores.md#darkstone)                      | `-64` to `-51` (`0`–`13` above world bottom)  | `28` veins/chunk (up to `20` blocks) + Meteorites      | Stone       | Darkstone                                        |
| [Meteorites & Asterite Debris](ores.md#meteorites-and-asterite-debris) | Surface                                       | `1` in `600` chunks (`25%` Asterite Debris core)       | Stone       | `1–3` Asterite Chunks *(Fortune applies)*        |

## <mark style="color:purple;">Arcane Crystal Ore</mark>

### <img src="../../../.gitbook/assets/Arcane Crystal Ore (1).png" alt="" data-size="line"><img src="../../../.gitbook/assets/Deepslate Arcane Crystal Ore.png" alt="" data-size="line"> **Arcane Crystal Ore & Deepslate Arcane Crystal Ore**

* **Generation:** Generates from **Y `-40` to `14`** in a triangle distribution peaking around **Y `-13`** (`3` veins per chunk, up to `5` blocks per vein).
* **Mining:** Requires an **Iron Pickaxe** or better. Drops `1` **Arcane Crystal** (affected by **Fortune**) and `2–5` XP, or the ore block itself with **Silk Touch**.

## <mark style="color:purple;">Runic Stone</mark>

### <img src="../../../.gitbook/assets/Runic Stone.png" alt="" data-size="line"><img src="../../../.gitbook/assets/Runic Deepslate.png" alt="" data-size="line"><img src="../../../.gitbook/assets/Runic Darkstone.png" alt="" data-size="line"> **Runic Stone, Runic Deepslate & Runic Darkstone**

* **Generation:** Generates in two underground layers across the Overworld:
  * **Upper layer:** **Y `-64` to `2`** (uniform, `3` veins per chunk, up to `5` blocks, `50%` discarded when exposed to air).
  * **Lower layer:** **Y `-64` to `-20`** (trapezoid peaking near world bottom, `5` veins per chunk, up to `7` blocks, `30%` discarded when exposed to air).
* **Mining:** Requires a **Diamond Pickaxe** or better. Drops `1` **Rune** (affected by **Fortune**) and `4–8` XP, or the ore block itself with **Silk Touch**. Runic blocks can also be melted directly in the [Clibano](blocks/clibano.md).

## <mark style="color:purple;">Stella Arcanum</mark>

### <img src="../../../.gitbook/assets/Stella Arcanum (1).png" alt="" data-size="line"> **Stella Arcanum**

* **Generation:** Generates uniformly from **Y `-44` to `42`** (`2` veins per chunk, up to `3` blocks per vein).
* **Mining:** Requires a **Diamond Pickaxe** or better. Drops `1` **Stellarite Piece** (not affected by **Fortune**).

{% hint style="warning" %}
Mining **Stella Arcanum** without **Silk Touch** triggers an explosion (default radius `3`, configurable). Mine it from a safe distance or use **Silk Touch** to collect the block safely without an explosion.
{% endhint %}

## <mark style="color:purple;">Darkstone</mark>

* **Generation:** Generates in large veins near the bottom of the Overworld — **0 to 13 blocks above world bottom** (**Y `-64` to `-51`** in a default Overworld; `28` veins per chunk, up to `20` blocks per vein). Darkstone also makes up **75%** of surface **Meteorite** cores.
* **Mining:** Requires a **Stone Pickaxe** or better. Used extensively to build the [Hephaestus Forge](blocks/hephaestus-forge/) and [Clibano](blocks/clibano.md).

## <mark style="color:purple;">Meteorites & Asterite Debris</mark>

<figure><img src="../../../.gitbook/assets/meteorite_crater.jpg" alt="Meteorite impact crater with Darkstone and Asterite Debris"><figcaption><p>A Meteorite impact crater containing a core of Darkstone and Asterite Debris surrounded by magma blocks and fire.</p></figcaption></figure>

* **Generation:** Rare surface craters (**1 in 600 chunks** across all Overworld biomes). Each impact carves a crater (`8`, `12`, or `15` block radius) lined with magma blocks and fire, with a rough spherical core (`2`–`4` block radius) composed of **75% Darkstone** and **25% Asterite Debris**.
* **Mining:** **Asterite Debris** requires a **Stone Pickaxe** or better and drops **1–3 Asterite Chunks** (affected by **Fortune**), or the block itself with **Silk Touch**.
* **Usage:** Melt **Asterite Chunks** in the [Clibano](blocks/clibano.md) (`500` ticks base) to cast **Asterite Ingots** or alloy **Stygian Steel Ingots**.

## <mark style="color:purple;">Surface Flora</mark>

* **Aurum Trees & Yellow Orchids:** Generate naturally in **Flower Forest** biomes.
* **Other Magical Plants:** **Aurum Saplings**, **Yellow Orchids**, **Fungyss**, and **Growing Edelwood** can all be created using an [Essence Cauldron](blocks/essence-cauldron.md). See [Trees](miscellaneous.md) for more details on F&A wood types.
