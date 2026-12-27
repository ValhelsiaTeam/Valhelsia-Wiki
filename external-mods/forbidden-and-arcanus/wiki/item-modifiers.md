---
description: >-
  Learn about all Item Modifiers in Forbidden & Arcanus, their effects,
  compatibilities, and how to apply them.
---

# Item Modifiers

Item Modifiers are special upgrades attached to tools, armor, and other equipment to grant powerful abilities and unique tooltip borders.

* Every item can hold **at most one modifier** at a time.
* Modifiers are applied in a **Smithing Table** using an **Item Modifier Smithing Template** (crafted by surrounding a Netherite Upgrade Smithing Template with 8 Darkstone), the target item, and the modifier's catalyst item (forged via a [Hephaestus Forge](blocks/hephaestus-forge/) ritual).
* Enchantment incompatibilities work both ways: a modifier cannot be applied to an item that already has an incompatible enchantment, and incompatible enchantments cannot be applied to an item that has the modifier.

{% hint style="info" %}
Looking to customize modifiers, combine effects, or add your own? See the [Item Modifiers Datapack Guide](datapack-guide/item-modifiers.md).
{% endhint %}

### Summary

| Modifier                                            | Catalyst Item         | Applicable Items                                | Incompatible With                | Effect                                                                                  |
| --------------------------------------------------- | --------------------- | ----------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------- |
| [Eternal](item-modifiers.md#eternal)                | Eternal Stella        | Any damageable item                             | Elytra; Unbreaking, Mending      | Makes the item completely unbreakable                                                   |
| [Fiery](item-modifiers.md#fiery)                    | Smelter Prism         | Pickaxes, Axes, Shovels, Hoes, Blacksmith Gavels | Silk Touch                       | Automatically smelts mined block drops                                                  |
| [Magnetized](item-modifiers.md#magnetized)          | Ferrognetic Mixture   | Boots                                           | —                                | Pulls dropped items within `2.5` blocks horizontally / `1.5` vertically (pauses sneaking) |
| [Demolishing](item-modifiers.md#demolishing)        | Terrastomp Prism      | Pickaxes, Axes, Shovels, Hoes, Blacksmith Gavels | —                                | Breaks a **3×3** area of matching blocks (disabled while sneaking)                      |
| [Aquatic](item-modifiers.md#aquatic)                | Sea Prism             | Helmets                                         | —                                | Heals **1 heart** every **5s** in water + removes underwater & airborne mining penalties |
| [Soulbound](item-modifiers.md#soulbound)            | Soul Binding Crystal  | Tools & Armor                                   | Curse of Vanishing               | Keeps the item in your inventory on death                                               |

## <mark style="color:purple;">Eternal</mark>

Makes an item completely **unbreakable**, preventing all durability loss.

* **Catalyst Item:** Eternal Stella (Tier 3 [Hephaestus Forge](blocks/hephaestus-forge/) ritual)
* **Applicable Items:** Any item with durability
* **Incompatible Items:** Elytra
* **Incompatible Enchantments:** Unbreaking, Mending

<figure><img src="../../../.gitbook/assets/2023-01-10_20.44.13.png" alt=""><figcaption><p>Applying the Eternal modifier to a Diamond Sword using an Eternal Stella.</p></figcaption></figure>

## <mark style="color:purple;">Fiery</mark>

Automatically **smelts** all mined block drops that have a smelting recipe.

* **Catalyst Item:** Smelter Prism ([Hephaestus Forge](blocks/hephaestus-forge/) ritual, requires Elementarium)
* **Applicable Items:** Pickaxes, Axes, Shovels, Hoes, and Blacksmith Gavels
* **Incompatible Enchantments:** Silk Touch

<figure><img src="../../../.gitbook/assets/2023-01-10_20.58.54.png" alt=""><figcaption><p>Applying the Fiery modifier to a Netherite Pickaxe using a Smelter Prism.</p></figcaption></figure>

## <mark style="color:purple;">Magnetized</mark>

While worn on your feet (and not broken), pulls nearby dropped items directly to you within **2.5 blocks horizontally** and **1.5 blocks vertically** around your hitbox. Item attraction pauses while sneaking.

* **Catalyst Item:** Ferrognetic Mixture ([Hephaestus Forge](blocks/hephaestus-forge/) ritual)
* **Applicable Items:** Boots

<figure><img src="../../../.gitbook/assets/2023-01-10_21.07.49.png" alt=""><figcaption><p>Applying the Magnetized modifier to Diamond Boots using a Ferrognetic Mixture.</p></figcaption></figure>

## <mark style="color:purple;">Demolishing</mark>

Mines a **3×3** area (radius `1`) perpendicular to the block face you are mining. Only neighboring blocks of the **same block type** as the center block are broken, and area mining is disabled while sneaking.

* **Catalyst Item:** Terrastomp Prism ([Hephaestus Forge](blocks/hephaestus-forge/) ritual, requires Elementarium)
* **Applicable Items:** Pickaxes, Axes, Shovels, Hoes, and Blacksmith Gavels

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption><p>Applying the Demolishing modifier to a Netherite Pickaxe using a Terrastomp Prism.</p></figcaption></figure>

## <mark style="color:purple;">Aquatic</mark>

Grants two underwater bonuses while worn on your head (and not broken) and your eyes are submerged in water:

* **Periodic Healing:** Restores **2.0 health (1 heart)** every **100 ticks (5 seconds)**.
* **Full Underwater Mining Speed:** Negates both the submerged mining speed penalty and the airborne/floating mining speed penalty while underwater.

* **Catalyst Item:** Sea Prism ([Hephaestus Forge](blocks/hephaestus-forge/) ritual, requires Elementarium)
* **Applicable Items:** Helmets

## <mark style="color:purple;">Soulbound</mark>

Preserves the modified item in your inventory upon death instead of dropping it.

* **Catalyst Item:** Soul Binding Crystal ([Hephaestus Forge](blocks/hephaestus-forge/) ritual, requires Divine Pact)
* **Applicable Items:** Tools and Armor
* **Incompatible Enchantments:** Curse of Vanishing
