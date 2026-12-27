---
description: Learn how to construct and use the Clibano multiblock for melting, storing molten materials, and alloying.
---

# Clibano

{% hint style="info" %}
This page documents the reworked **26.4.1+** Clibano (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Clibano guide](../1.21.x/blocks/clibano.md).
{% endhint %}

The **Clibano** is a 3×3×3 multiblock furnace that melts ores and raw materials into internal **Molten Materials**, which can then be cast back into items or combined into powerful **Alloys** such as Deorum, Stygian Steel, and cheaper Netherite.

## <mark style="color:purple;">Setup</mark>

To construct the Clibano multiblock, gather the following materials:

* **17 Polished Darkstone Bricks**
* **8 Polished Darkstone** (for the 8 outer corners)
* **1 Clibano Core** (placed in the center of the front face)
* **1 Mundabitur Dust**

<figure><img src="../../../../.gitbook/assets/clibano_combustion.png" alt=""><figcaption><p>Place the blocks in this 3×3×3 pattern, leaving the single center block inside empty (air).</p></figcaption></figure>

Right-click the **Clibano Core** with **Mundabitur Dust** to transform the structure into the Clibano.

<figure><img src="../../../../.gitbook/assets/clibano_multiblock.jpg" alt="The completed Clibano multiblock"><figcaption><p>The formed Clibano multiblock.</p></figcaption></figure>

{% hint style="info" %}
If any blocks are missing or misplaced when you click the Clibano Core with Mundabitur Dust, an in-world **Multiblock Hint** overlay highlights the exact blocks still needed. Holding one of the required blocks highlights where it belongs.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/clibano_multiblock_hint.jpg" alt="Clibano Multiblock Hint overlay"><figcaption><p>The in-world Multiblock Hint highlighting missing Polished Darkstone and Polished Darkstone Bricks.</p></figcaption></figure>

## <mark style="color:purple;">How It Works</mark>

Unlike a vanilla furnace, the Clibano separates **melting** from **casting**:

<figure><img src="../../../../.gitbook/assets/clibano_gui.jpg" alt="The Clibano menu interface"><figcaption><p>The Clibano menu showing the Material &amp; Alloy List on the left, two active melting slots, Ectoplasm-fueled Soul Fire, enhancer slots, and Diamond casting into the output slot.</p></figcaption></figure>

### Melting & Molten Material Storage

* Place furnace fuel in the **fuel slot** and up to two items in the **two melting input slots** to melt them in parallel.
* Each completed melt adds molten material into the Clibano's internal storage rather than outputting an item directly.
* Molten materials are measured in **units**, where **9 units = 1 full item/ingot**. Each built-in molten material can store up to **256 items (2,304 units)**. If storage for a material is full, melting pauses for that input slot until space is freed.

### Casting & Alloying

* On the left side of the Clibano menu is a scrollable **Material & Alloy List** showing every stored molten material alongside all available alloy recipes.
* **Casting a stored material:** Click any stored material slot to select it. The Clibano automatically casts **9 units → 1 item** every **20 ticks (1 second)** into the output slot.
* **Casting an alloy:** Click any alloy slot to select it. When the required molten materials are stored (and any required enhancers are installed), the Clibano casts the alloy into the output slot (**100 ticks / 5 seconds** for built-in alloys). Hovering an alloy slot displays its required materials and highlights any missing enhancers in red.

## <mark style="color:purple;">Ectoplasm & Fire Types</mark>

The Clibano has an internal **[Ectoplasm](../essences.md#ectoplasm)** tank (capacity **250**). Insert Ectoplasm-providing items into the Ectoplasm slot (such as **Souls**, **Corrupt Souls**, **Enchanted Souls**, **Ectoplasm Bottles**, or an **Essence Utrem Jar** filled with Ectoplasm) to superheat the furnace:

| Fire Type     | Melting Speed | How to Activate                                                                                                               |
| ------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Fire**      | `1.0×`        | Default when burning standard furnace fuel without Ectoplasm.                                                                 |
| **Soul Fire** | `1.5×`        | Activates automatically while actively melting if Ectoplasm is stored. Consumes **1 Ectoplasm** every **150 ticks (7.5s)**.   |

<figure><img src="../../../../.gitbook/assets/clibano_soul_fire.jpg" alt="Clibano burning with Soul Fire"><figcaption><p>A Clibano actively burning with Soul Fire powered by Ectoplasm.</p></figcaption></figure>

## <mark style="color:purple;">Enhancer Slots</mark>

The Clibano has **2 Enhancer Slots** (duplicate enhancers cannot be installed at the same time):

* **[Crimson Stone](../items/enhancer-relics.md#crimson-stone):** Increases Ectoplasm burn duration by **+30%** (`150` → `195` ticks / `7.5s` → `9.75s` per Ectoplasm).
* **[Artisan Relic](../items/enhancer-relics.md#artisan-relic):** Used to unlock rare alloy recipes (supported by custom data packs).

{% hint style="info" %}
Pack developers can add custom molten materials, melting recipes, and alloying recipes via data packs — see the [Clibano Molten Materials Datapack Guide](../datapack-guide/clibano-molten-materials.md).
{% endhint %}

## <mark style="color:purple;">Recipes</mark>

### Built-in Alloying Recipes

| Alloy Result             | Required Molten Materials                                                                     | Casting Time       |
| ------------------------ | --------------------------------------------------------------------------------------------- | ------------------ |
| **Deorum Ingot**         | `2` Gold (`18`) + `4` Arcane Crystal (`36`)                                                   | `100` ticks (5s)   |
| **Netherite Ingot**      | `3` Netherite (`27`) + `3` Gold (`27`)                                                        | `100` ticks (5s)   |
| **Stygian Steel Ingot**  | `4` Copper (`36`) + `2` Iron (`18`) + `2` Gold (`18`) + `4` Asterite (`36`)                   | `100` ticks (5s)   |

### Built-in Melting Recipes

| Input                                | Molten Material (Amount)  | Casts Into             | Base Melting Time (`1.0×`) |
| ------------------------------------ | ------------------------- | ---------------------- | -------------------------- |
| Coal Ore / Deepslate Coal Ore        | Coal (`9`)                | Coal                   | `100` ticks (5s)           |
| Iron Ore / Raw Iron                  | Iron (`9`)                | Iron Ingot             | `100` ticks (5s)           |
| Copper Ore / Raw Copper              | Copper (`9`)              | Copper Ingot           | `100` ticks (5s)           |
| Gold Ore / Raw Gold                  | Gold (`9`)                | Gold Ingot             | `100` ticks (5s)           |
| Lapis Lazuli Ore                     | Lapis Lazuli (`9`)        | Lapis Lazuli           | `100` ticks (5s)           |
| Diamond Ore                          | Diamond (`9`)             | Diamond                | `100` ticks (5s)           |
| Emerald Ore                          | Emerald (`9`)             | Emerald                | `100` ticks (5s)           |
| Ancient Debris                       | Netherite (`9`)           | Netherite Scrap        | `100` ticks (5s)           |
| Arcane Crystal                       | Arcane Crystal (`9`)      | Arcane Crystal Dust    | `100` ticks (5s)           |
| Runic Stone / Deepslate / Darkstone  | Rune (`9`)                | Rune                   | `100` ticks (5s)           |
| Asterite Chunk                       | Asterite (`9`)            | Asterite Ingot         | `500` ticks (25s)          |
