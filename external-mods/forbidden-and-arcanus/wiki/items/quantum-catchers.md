---
description: >-
  Learn how to craft and use Quantum Catchers, Dyed Quantum Catchers, and the
  Boss Catcher to capture and transport mobs.
---

# Quantum Catchers

### <img src="../../../../.gitbook/assets/Quantum Catcher.png" alt="" data-size="line"> **Quantum Catcher & Boss Catcher**

**Quantum Catchers** allow you to capture living mobs inside an item and safely release them elsewhere while preserving their data (health, name, equipment, etc.).

## <mark style="color:purple;">Usage & Aureal Cost</mark>

* **Capture:** Aim at a living mob with an empty catcher to preview its capture cost in-world, then right-click to capture it. If you have enough personal **[Aureal](../essences.md#aureal)**, the mob is stored inside the catcher and its name/type is shown in the tooltip. *(Holding a catcher automatically displays your Aureal meter above the hotbar.)*
* **Release:** Right-click any block with a filled catcher to summon the stored mob facing you. The catcher becomes empty and can be reused indefinitely.

<figure><img src="../../../../.gitbook/assets/quantum_catcher_cost.jpg" alt="Previewing Aureal capture cost on a Cow"><figcaption><p>Aiming at a mob previews its Aureal capture cost (5 Aureal for a Cow) and displays your Aureal meter.</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/quantum_catcher_tooltip.png" alt="Quantum Catcher tooltip showing stored Cow"><figcaption><p>A filled Quantum Catcher displays the stored entity in its tooltip.</p></figcaption></figure>

Capturing a mob consumes personal **Aureal** based on the mob's **maximum health**:

| Mob Category               | Aureal Cost Formula              | Examples                                                  |
| -------------------------- | -------------------------------- | --------------------------------------------------------- |
| **Friendly mobs**          | `floor(0.5 × max health)`        | Cow (`10` HP) = `5` Aureal · Villager (`20` HP) = `10` Aureal |
| **Hostile / non-friendly** | `floor(1.1 × max health)`        | Zombie (`20` HP) = `22` Aureal · Enderman (`40` HP) = `44` Aureal |

If you do not have enough Aureal, the capture fails. Restore Aureal by drinking **Aureal Bottles** (`+35`), throwing **Splash Aureal Bottles** (`+30`), or wearing armor with **Aureal Regeneration** (see [Essences](../essences.md#aureal)).

## <mark style="color:purple;">Variants & Crafting</mark>

### Quantum Catcher

Can capture any living entity except players and bosses (`#c:bosses`).

Forged via a **Tier 1 [Hephaestus Forge](../blocks/hephaestus-forge/README.md) ritual**:

| Field                | Value                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------- |
| **Forge Tier**       | Tier 1+                                                                                |
| **Main Ingredient**  | `1×` **Quantum Core** *(shapeless: `1×` Rune + `1×` Flint + `1×` Mundabitur Dust)*     |
| **Pedestal Inputs**  | `4×` **Spawner Scrap**                                                                 |
| **Required Essences**| `200` Aureal, `5` Ectoplasm, `1,200` Blood, `155` Experience                           |

### Dyed Quantum Catchers

A **Quantum Catcher** can be dyed into any of the **16 Minecraft dye colors** by placing it in the center of a crafting grid with **4 matching Dyes** above, below, left, and right (`+` pattern). Dyed variants function identically to the standard Quantum Catcher and are great for organizing captured mobs.

<figure><img src="../../../../.gitbook/assets/quantum_catcher_dyed.jpg" alt="Dyed Quantum Catcher color variants"><figcaption><p>Examples of Dyed Quantum Catcher color variants.</p></figcaption></figure>

### Boss Catcher

An upgraded catcher capable of capturing **boss mobs** (`#c:bosses`) in addition to normal mobs (only players are blacklisted by default).

Forged via a **Tier 4 [Hephaestus Forge](../blocks/hephaestus-forge/README.md) ritual**:

| Field                | Value                                                          |
| -------------------- | -------------------------------------------------------------- |
| **Forge Tier**       | Tier 4+                                                        |
| **Main Ingredient**  | `1×` **Quantum Catcher**                                       |
| **Pedestal Inputs**  | `1×` **Nether Star**, `3×` **Stellarite Piece**                |
| **Required Essences**| `500` Aureal, `10` Ectoplasm, `7,500` Blood, `1,200` Experience |

{% hint style="info" %}
**For Modpack Developers:** Blacklisted entities can be customized via the `#forbidden_arcanus:quantum_catcher_blacklisted` and `#forbidden_arcanus:boss_catcher_blacklisted` entity type tags. Capture costs and behavior are driven by the `forbidden_arcanus:entity_catcher` item data component.
{% endhint %}
