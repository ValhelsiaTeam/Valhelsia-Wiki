---
description: Overview of tools, armor, weapons, and utility items in Forbidden & Arcanus.
---

# Items

## <mark style="color:purple;">Dedicated Guides</mark>

{% content-ref url="enhancer-relics.md" %}
[Enhancer Relics](enhancer-relics.md)
{% endcontent-ref %}

{% content-ref url="../item-modifiers.md" %}
[Item Modifiers](../item-modifiers.md)
{% endcontent-ref %}

{% content-ref url="quantum-catchers.md" %}
[Quantum Catchers](quantum-catchers.md)
{% endcontent-ref %}

## <mark style="color:purple;">Tools</mark>

### <img src="../../../../.gitbook/assets/Soul Extractor.png" alt="" data-size="line"> **Soul Extractor**

Hold right-click on [Soul Sand](https://minecraft.wiki/w/Soul\_Sand) (`35` ticks) to convert it into **Soulless Sand** and store **21 [Ectoplasm](../essences.md#ectoplasm)** inside the extractor (up to **1,500 Ectoplasm** capacity). Insert the Soul Extractor directly into a [Hephaestus Forge](../blocks/hephaestus-forge/README.md) or [Clibano](../blocks/clibano.md) Ectoplasm slot, or right-click an **Utrem Jar** or **Cauldron** to transfer the stored Ectoplasm.

### **Blacksmith Gavel**

Blacksmith Gavels come in six tiers (**Wooden**, **Stone**, **Golden**, **Iron**, **Diamond**, and **Netherite**). They work as heavy pickaxes and slow, hard-hitting melee weapons with two special abilities:

* **Ore Duplication:** Mining ores without Silk Touch has a **30% chance** to double the dropped ore items.
* **Starting Rituals:** Right-click a [Hephaestus Forge](../blocks/hephaestus-forge/README.md) with any Blacksmith Gavel to start a valid ritual (consumes **50 durability** per ritual).

{% hint style="info" %}
Modpack authors can exclude specific ores from gavel duplication using the `#forbidden_arcanus:blacksmith_gavel_unaffected` block tag.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/Blacksmith Gavel - Ore Duplication.png" alt="Blacksmith Gavel ore duplication"><figcaption><p>A Gold Ore block dropping doubled Raw Gold when mined with a Blacksmith Gavel.</p></figcaption></figure>

### <img src="../../../../.gitbook/assets/Edelwood Bucket.png" alt="" data-size="line"> **Edelwood Bucket**

A multi-capacity bucket crafted from Edelwood that can hold multiple scoops of a single fluid or material at once: up to **4 Water**, **3 Lava**, **4 Milk**, or **3 Powder Snow**.

## <mark style="color:purple;">Combat & Armor</mark>

### <img src="../../../../.gitbook/assets/Draco Arcanus Scepter.png" alt="" data-size="line"> **Draco Arcanus Scepter**

Hold right-click (`30` ticks, `10`-tick cooldown) to fire an **Energy Ball** that calls down lightning on impact.

### **Special Arrows**

* **Boom Arrow:** Triggers an explosion on hitting a living entity (explosion radius and block damage are configurable).
* **Draco Arcanus Arrow:** Spawns a lingering Dragon's Breath cloud of **Instant Damage II** (expanding from radius `2` to `7` over `20` seconds) upon hitting a living entity.

### **Draco Arcanus & Tyr Armor**

High-tier armor sets forged in the [Hephaestus Forge](../blocks/hephaestus-forge/README.md) that passively regenerate your personal **[Aureal](../essences.md#aureal)** every **5 seconds**:

| Armor Set        | Defense (Boots / Legs / Chest / Helm) | Toughness | Knockback Res. | Aureal Regen (per piece / full set) |
| ---------------- | ------------------------------------- | --------- | -------------- | ----------------------------------- |
| **Draco Arcanus**| `6 / 8 / 10 / 6`                      | `2.0`     | `0.0`          | `+1 / +1 / +2 / +1` (**+5** / 5s)   |
| **Tyr**          | `7 / 10 / 12 / 8`                     | `3.0`     | `0.1`          | `+2 / +3 / +3 / +2` (**+10** / 5s)  |

*(Tyr Armor is created by transmuting Draco Arcanus Armor pieces in a Tier 4 Hephaestus Forge ritual, preserving enchantments and item modifiers.)*

## <mark style="color:purple;">Utility & Materials</mark>

### <img src="../../../../.gitbook/assets/Spectral Eye Amulet.png" alt="" data-size="line"> **Spectral Eye Amulet**

While in your inventory and activated, grants **Spectral Vision**, highlighting nearby entities with a glowing outline. Right-click the amulet in hand to toggle it on or off.

<figure><img src="../../../../.gitbook/assets/Glowing Effect.png" alt="Spectral Eye Amulet glowing effect"><figcaption><p>Entities highlighted while the Spectral Eye Amulet is active.</p></figcaption></figure>

### <img src="../../../../.gitbook/assets/Mundabitur Dust.png" alt="" data-size="line"> **Mundabitur Dust**

Used to activate Forbidden & Arcanus multiblocks and structures:

* Sneak + right-click a **Smithing Table** on the Forge base to create a [Hephaestus Forge](../blocks/hephaestus-forge/README.md).
* Right-click a **Clibano Core** on the Clibano base to form a [Clibano](../blocks/clibano.md).
* Right-click an **Arcane Crystal Block** stacked on Arcane Polished Darkstone to form an **Arcane Crystal Obelisk**.
* Right-click a [Creeper](https://minecraft.wiki/w/Creeper) to turn it into a **Charged Creeper**.

### <img src="../../../../.gitbook/assets/Arcane Bone Meal.png" alt="" data-size="line"> **Arcane Bone Meal**

* Right-click vanilla **Farmland** to convert it into **[Magical Farmland](../blocks/README.md#magical-farmland)** (doubles crop drops).
* Right-click crops, saplings, mushrooms, Fungyss, or Growing Edelwood to grow them to maturity in a single use.

### **Containment Capsule & Encapsulated Black Hole**

Crafted from `2×` Quartz, `3×` Iron Nuggets, `1×` Utrem Jar, `2×` Iron Ingots, and `1×` Ender Pearl Fragment. Right-click a **[Black Hole](../blocks/README.md#black-hole)** to capture it as an **Encapsulated Black Hole** and redeploy it elsewhere (returning the empty Containment Capsule).

### <img src="../../../../.gitbook/assets/Eternal Stella.png" alt="" data-size="line"> **Eternal Stella**

Forged in a Tier 3 [Hephaestus Forge](../blocks/hephaestus-forge/README.md) ritual (`1× Diamond` main + `3× Condensed Experience` and `1× Stellarite Piece` on pedestals). Combine it with a damageable item and an **Item Modifier Smithing Template** in a [Smithing Table](https://minecraft.wiki/w/Smithing\_Table) to apply the **[Eternal](../item-modifiers.md#eternal)** modifier.

### <img src="../../../../.gitbook/assets/Test Tube.png" alt="" data-size="line"> **Test Tube**

Hold a Test Tube in your **offhand** while melee-attacking mobs to collect **20 Blood per 1 damage dealt** (up to **3,000 Blood** stored). Insert the filled Blood Test Tube into a Hephaestus Forge, Utrem Jar, or Cauldron. See [Essences](../essences.md#blood).

### **Condensed Experience**

Produced by a [Black Hole](../blocks/README.md#black-hole) for every **91 Experience** it absorbs. Can be consumed or inserted into a Hephaestus Forge, Utrem Jar, or Cauldron for **91 [Experience](../essences.md#experience)**.

### <img src="../../../../.gitbook/assets/Aureal Bottle (2).png" alt="" data-size="line"> **Aureal & Ectoplasm Bottles**

* **Aureal Bottle (`35` Aureal) & Splash Aureal Bottle (`30` Aureal):** Restore personal player Aureal or supply Aureal to a Forge, Utrem Jar, or Cauldron.
* **Ectoplasm Bottle (`21` Ectoplasm):** Supplies Ectoplasm to a Forge, Clibano, Utrem Jar, or Cauldron.

### <img src="../../../../.gitbook/assets/Spawner Scrap.png" alt="" data-size="line"> **Spawner Scrap**

Drops when breaking a Monster Spawner. Used in the **Tier 2 Hephaestus Forge** upgrade ritual and the **[Quantum Catcher](quantum-catchers.md)** ritual.

### <img src="../../../../.gitbook/assets/Dragon Scale.png" alt="" data-size="line"> **Dragon Scales**

Found in **End City Treasure** chests (**56%** chance for `1–2` scales). Used alongside its Silver, Golden, and Aquatic variants to craft **Draco Arcanus Armor**, **Tyr Armor**, the **Tier 5 Hephaestus Forge** upgrade, and the **Arcane Dragon Egg**.
