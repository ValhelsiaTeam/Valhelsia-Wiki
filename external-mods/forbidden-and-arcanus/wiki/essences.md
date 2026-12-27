---
description: >-
  Learn about all four Essences in Forbidden & Arcanus — how to gather, store,
  transfer, and use Aureal, Ectoplasm, Blood, and Experience.
---

# Essences

{% hint style="info" %}
This page documents **26.4.1+** (F&A 2.9.0+). For Minecraft 1.21.x, see the [1.21.x Essence Providers guide](1.21.x/blocks/hephaestus-forge/essence-providers.md).
{% endhint %}

**Essences** are the four magical energies that power Forbidden & Arcanus: **Aureal**, **Ectoplasm**, **Blood**, and **Experience**.

## <mark style="color:purple;">Where Essences Are Used</mark>

| System                                                  | Essences Used                           | Purpose                                                                                      |
| ------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------- |
| **[Hephaestus Forge](blocks/hephaestus-forge/README.md)** | Aureal, Ectoplasm, Blood, Experience    | Powers crafting rituals and Tier 2–5 Forge upgrades                                          |
| **[Clibano](blocks/clibano.md)**                        | Ectoplasm (`250` capacity)              | Activates `1.5×` speed **Soul Fire** (`1` Ectoplasm per `150` ticks, or `195` with Crimson Stone) |
| **[Essence Cauldron](blocks/essence-cauldron.md)**      | Aureal, Ectoplasm, Blood, Experience (`3,000` capacity) | Infuses dropped items into magical saplings and plants                                       |
| **Player Aureal Pool**                                  | Aureal (`100` base max)                 | Personal energy spent by items such as [Quantum Catchers](items/quantum-catchers.md) and Boss Catchers |

## <mark style="color:purple;">Storing & Transferring Essences</mark>

### Utrem Jars

Right-click a placed **Utrem Jar** with any essence-providing item to store up to **10,000** units of a single essence type inside it.

* Filled **Aureal** jars emit light level `7`, and filled **Experience** jars emit light level `13`.
* Breaking a filled Utrem Jar preserves its stored essence. You can carry it and insert it directly into any **Hephaestus Forge** or **Clibano** essence slot, or right-click a vanilla **Cauldron** to pour it in.

<figure><img src="../../../.gitbook/assets/essence_utrem_jars.jpg" alt="Filled Essence Utrem Jars"><figcaption><p>Utrem Jars filled with Aureal, Ectoplasm, Blood, and Experience.</p></figcaption></figure>

### Automated Transfer (Quantum Injector)

A **[Quantum Injector](blocks/quantum-injector.md)** placed within **4 blocks** of a [Hephaestus Forge](blocks/hephaestus-forge/README.md) automatically pulls **5 essence every 5 ticks (20 essence/second)** from any filled **Essence Utrem Jars** within **8 blocks** into the Forge whenever a matching essence bar is not full.

## <mark style="color:purple;">Aureal</mark>

* **Item Sources:** Insert **Aureal Bottles** or **Splash Aureal Bottles** into a Forge, Utrem Jar, or Cauldron.
* **Passive Forge Generation:** Place an **[Arcane Crystal Obelisk](blocks/hephaestus-forge/README.md#arcane-crystal-obelisk)** within **4 blocks** of a Hephaestus Forge to passively generate **1 Aureal every 5 seconds (100 ticks)**.
* **Personal Player Aureal:** Every player has a personal Aureal pool (**100** base max) used by items like Quantum Catchers. Drinking an **Aureal Bottle** (`+35`) or throwing a **Splash Aureal Bottle** (`+30`) restores player Aureal, and holding an Aureal Bottle displays your Aureal meter on screen. Armor with the **Aureal Regeneration** attribute (such as Draco Arcanus and Tyr armor) passively regenerates player Aureal every **5 seconds**.

<table><thead><tr><th width="475">Item / Source</th><th>Amount</th></tr></thead><tbody><tr><td><img src="../../../.gitbook/assets/Aureal Bottle.png" alt="" data-size="line"> Aureal Bottle</td><td>35</td></tr><tr><td><img src="../../../.gitbook/assets/Splash Aureal Bottle.png" alt="" data-size="line"> Splash Aureal Bottle</td><td>30</td></tr><tr><td><img src="../../../.gitbook/assets/Arcane Crystal Obelisk.png" alt="" data-size="line"> Arcane Crystal Obelisk</td><td>1 / 5s (passive to Forge)</td></tr></tbody></table>

## <mark style="color:purple;">Ectoplasm</mark>

There are two main ways to gather Ectoplasm:

1. **Soul Extractor on Soul Sand:** Hold right-click on **Soul Sand** (`35` ticks) with a **Soul Extractor** to convert it into **Soulless Sand** and store **21 Ectoplasm** inside the extractor (capacity **1,500 Ectoplasm**). Place the Soul Extractor into a Hephaestus Forge or Clibano Ectoplasm slot (or right-click an Utrem Jar or Cauldron) to transfer the stored Ectoplasm.
2. **Lost Souls:** Occasionally spawn wandering through the Overworld, or can be spawned when killing mobs with the **Soul Looting** enchantment (**5% chance per level**). Killing Lost Souls drops Soul items in three variants: **Soul**, **Corrupt Soul**, and **Enchanted Soul**.

<table><thead><tr><th width="475">Item</th><th>Amount</th></tr></thead><tbody><tr><td><img src="../../../.gitbook/assets/Soul.png" alt="" data-size="line"> Soul</td><td>1</td></tr><tr><td><img src="../../../.gitbook/assets/Corrupt Soul.png" alt="" data-size="line"> Corrupt Soul</td><td>1</td></tr><tr><td><img src="../../../.gitbook/assets/Enchanted Soul.png" alt="" data-size="line"> Enchanted Soul</td><td>10</td></tr><tr><td>Ectoplasm Bottle</td><td>21</td></tr><tr><td><img src="../../../.gitbook/assets/Soul Extractor.png" alt="" data-size="line"> Soul Extractor</td><td>Up to 1,500 stored (21 per Soul Sand)</td></tr></tbody></table>

## <mark style="color:purple;">Blood</mark>

Blood is gathered by damaging living entities:

* **Near the Forge:** Any living entity damaged within **5 blocks** of a Hephaestus Forge adds **20 Blood per 1 damage dealt** (40 Blood per heart) directly to the Forge's Blood bar.
* **Test Tube:** Hold a **Test Tube** in your **offhand** while melee-attacking mobs to collect **20 Blood per 1 damage dealt** (up to **3,000 Blood** per Blood Test Tube). Insert the filled Blood Test Tube into the Forge's Blood slot (or pour it into an Utrem Jar or Cauldron).

<table><thead><tr><th width="475">Item / Source</th><th>Amount</th></tr></thead><tbody><tr><td>Entity damage within 5 blocks of the Forge</td><td>20 per 1 damage (40 / heart)</td></tr><tr><td><img src="../../../.gitbook/assets/Test Tube.png" alt="" data-size="line"> Blood Test Tube (offhand melee damage)</td><td>Up to 3,000 stored (20 per 1 damage)</td></tr></tbody></table>

## <mark style="color:purple;">Experience</mark>

Experience must be supplied in item form:

* **Black Hole → Condensed Experience:** Drop experience orbs (or XP items) into a [Black Hole](blocks/README.md#black-hole). For every **91 Experience** absorbed, the Black Hole ejects **1 Condensed Experience**.
* **Bottle o' Enchanting:** Can also be inserted directly into an Experience slot, Utrem Jar, or Cauldron.

<table><thead><tr><th width="475">Item</th><th>Amount</th></tr></thead><tbody><tr><td>Condensed Experience</td><td>91</td></tr><tr><td><img src="../../../.gitbook/assets/Experience Bottle.png" alt="" data-size="line"> Bottle o' Enchanting (Experience Bottle)</td><td>15</td></tr></tbody></table>
