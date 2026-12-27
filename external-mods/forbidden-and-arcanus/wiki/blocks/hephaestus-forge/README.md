---
description: >-
  Learn everything you need to know about the Hephaestus Forge - the main
  multiblock in Forbidden & Arcanus.
---

# Hephaestus Forge

{% hint style="info" %}
This page documents the **26.4.1+** Hephaestus Forge (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Hephaestus Forge guide](../../1.21.x/blocks/hephaestus-forge/README.md).
{% endhint %}

The **Hephaestus Forge** is the central crafting multiblock in Forbidden & Arcanus. It channels four essences and pedestal sacrifices into rituals to forge relics, item modifier catalysts, high-tier armor, and Forge upgrades.

## <mark style="color:purple;">Setup</mark>

To build the Hephaestus Forge base, gather the following materials:

* **48 Polished Darkstone**
* **9 Gilded Chiseled Polished Darkstone**
* **4 Chiseled Arcane Polished Darkstone**
* **1 Smithing Table**
* **1 Mundabitur Dust**

<figure><img src="../../../../../.gitbook/assets/hephaestus_altar.png" alt="Hephaestus Forge base pattern"><figcaption><p>Build this 9×9 base pattern first, then place the Smithing Table on the central Gilded Chiseled Polished Darkstone block.</p></figcaption></figure>

Once the base is built, place the **Smithing Table** in the center and **sneak + right-click** it with **Mundabitur Dust**. A bolt of corrupted lightning will strike the Smithing Table and transform it into a Tier 1 **Hephaestus Forge**.

{% hint style="info" %}
If any blocks are missing or misplaced when you click the Smithing Table with Mundabitur Dust, an in-world **Multiblock Hint** overlay highlights the exact blocks still needed. Holding one of the required blocks highlights where it belongs.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/hephaestus_forge_multiblock_hint.jpg" alt="Hephaestus Forge Multiblock Hint overlay"><figcaption><p>The in-world Multiblock Hint highlighting missing Polished Darkstone, Gilded Chiseled Polished Darkstone, and Chiseled Arcane Polished Darkstone blocks.</p></figcaption></figure>

## <mark style="color:purple;">Menu & Essences</mark>

Opening the Hephaestus Forge displays:

<figure><img src="../../../../../.gitbook/assets/hephaestus_forge_gui.jpg" alt="Hephaestus Forge menu interface"><figcaption><p>The Hephaestus Forge menu (Tier 1) showing the center main slot, 4 enhancer slots (1 unlocked per tier up to Tier 4), 4 essence bars, and side essence input slots.</p></figcaption></figure>

* **Main Slot (center):** Holds the ritual's main ingredient (and receives the crafted result item).
* **4 Enhancer Slots (around the main slot):** Hold [Enhancer Relics](../../items/enhancer-relics.md). Enhancer slots unlock progressively as you upgrade the Forge (1 slot at Tier 1 up to all 4 slots at Tier 4+). Some rituals require specific enhancers (such as Elementarium or Divine Pact), while others reduce essence costs. Duplicate enhancers cannot be installed at the same time.
* **4 Essence Bars & Input Slots:** Store the four essence types consumed by rituals:
  * **Aureal**
  * **Ectoplasm**
  * **Blood**
  * **Experience**

Looking directly at the Hephaestus Forge in-world also shows a floating overlay with its current stored essence levels:

<figure><img src="../../../../../.gitbook/assets/hephaestus_forge_label.jpg" alt="Hephaestus Forge floating essence label"><figcaption><p>Looking at the Hephaestus Forge displays its current stored essences in-world.</p></figcaption></figure>

{% hint style="info" %}
See [Essence Providers](essence-providers.md) for every way to collect and store the four essences, and [Enhancer Relics](../../items/enhancer-relics.md) for all enhancer effects.
{% endhint %}

## <mark style="color:purple;">Pedestals</mark>

Rituals require additional ingredients placed on **Pedestals** surrounding the Hephaestus Forge. Up to **8 Pedestals** can be placed on the 8 outer **Gilded Chiseled Polished Darkstone** blocks of the base.

There are two types of Pedestals:

* **Darkstone Pedestal:** Standard pedestal; right-click to place or retrieve an item.
* **Magnetized Darkstone Pedestal:** Created by using a **Ferrognetic Mixture** on a Darkstone Pedestal. Automatically picks up dropped items tossed onto it, making ritual automation easier.

<figure><img src="../../../../../.gitbook/assets/Pedestal Types.png" alt="Darkstone Pedestal and Magnetized Darkstone Pedestal"><figcaption><p>The two Pedestal types: Darkstone Pedestal and Magnetized Darkstone Pedestal.</p></figcaption></figure>

## <mark style="color:purple;">Arcane Crystal Obelisk</mark>

Aureal can be generated passively using **Arcane Crystal Obelisks**. Place **2 Arcane Crystal Blocks** on top of **1 Arcane Polished Darkstone** block, then right-click with **Mundabitur Dust** to form the obelisk.

When placed within **4 blocks** of a Hephaestus Forge (such as on one of the pedestal spots), each active obelisk generates **1 Aureal every 100 ticks (5 seconds)** directly into the Forge.

<figure><img src="../../../../../.gitbook/assets/2023-02-09_19.21.08.png" alt="Arcane Crystal Obelisk before and after transformation"><figcaption><p>Left: the structure before transformation. Right: the finished Arcane Crystal Obelisk.</p></figcaption></figure>

<figure><img src="../../../../../.gitbook/assets/2023-02-09_18.17.12.png" alt="Completed Hephaestus Forge setup from above"><figcaption><p>Example Hephaestus Forge setup with Pedestals and an Arcane Crystal Obelisk.</p></figcaption></figure>

## <mark style="color:purple;">Starting a Ritual</mark>

1. Place the ritual's main ingredient in the Forge's center slot, all required pedestal items on the surrounding Pedestals, and any required enhancers in the enhancer slots.
2. Fill the Forge's essence bars to at least the required amounts (after any enhancer discounts). When everything matches a valid ritual, an indicator ring appears around the Forge.
3. Right-click the Hephaestus Forge with any **[Blacksmith Gavel](../../items/#blacksmith-gavel)** (starting a ritual consumes **50 durability** from the gavel).

Most rituals take **500 ticks (25 seconds)** to complete. If multiple rituals match the same items, the Forge prioritizes the ritual requiring the most enhancers.

## <mark style="color:purple;">Tiers & Upgrading</mark>

The Hephaestus Forge has **5 tiers**. Higher tiers unlock more advanced rituals and increase maximum essence storage:

| Tier | Enhancer Slots | Max Aureal | Max Ectoplasm | Max Blood | Max Experience |
| ---- | -------------- | ---------- | ------------- | --------- | -------------- |
| **1** | `1` | `1,000` | `10` | `10,000` | `900` |
| **2** | `2` | `3,000` | `50` | `15,000` | `1,350` |
| **3** | `3` | `5,000` | `100` | `30,000` | `2,500` |
| **4** | `4` | `10,000` | `500` | `50,000` | `5,000` |
| **5** | `4` | `20,000` | `1,000` | `100,000` | `7,500` |

### Tier Upgrade Rituals

To advance to the next tier, perform the corresponding upgrade ritual at your current Forge tier (all upgrade rituals require the exact previous tier):

| Target Tier | Main Ingredient | Pedestal Ingredients | Required Essences |
| ----------- | --------------- | -------------------- | ----------------- |
| **Tier 2** | `1×` Edelwood Planks | `4×` Arcane Crystal, `4×` Spawner Scrap | `500` Aureal, `10` Ectoplasm, `6,000` Blood |
| **Tier 3** | `1×` Chiseled Polished Darkstone | `4×` Arcane Crystal, `4×` Deorum Ingot | `1,000` Aureal, `50` Ectoplasm, `9,000` Blood |
| **Tier 4** | `1×` Chiseled Polished Darkstone | `4×` Stellarite Piece, `4×` Rune | `2,000` Aureal, `100` Ectoplasm, `12,000` Blood |
| **Tier 5** | `1×` Stellarite Block | `4×` Sculk Catalyst, `2×` Dark Nether Star, `2×` Dragon Scale | `5,000` Aureal, `500` Ectoplasm, `20,000` Blood |

{% hint style="info" %}
Pack developers can customize or add rituals via data packs — see the [Hephaestus Forge Rituals Datapack Guide](../../datapack-guide/hephaestus-forge-rituals.md).
{% endhint %}
