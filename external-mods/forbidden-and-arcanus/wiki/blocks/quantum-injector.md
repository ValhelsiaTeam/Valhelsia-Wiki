---
description: >-
  Learn how to craft and use the Quantum Injector to automatically transfer
  essences from Utrem Jars into a Hephaestus Forge.
---

# Quantum Injector

The **Quantum Injector** automatically transfers [Essences](../essences.md) from nearby filled **Utrem Jars** directly into a [Hephaestus Forge](hephaestus-forge/README.md), letting you keep your Forge topped up without manually inserting bottles or jars.

<figure><img src="../../../../.gitbook/assets/quantum_injector_active.jpg" alt="Unfolded Quantum Injector transferring Aureal into a Hephaestus Forge"><figcaption><p>An unfolded Quantum Injector streaming Aureal from a nearby Utrem Jar into the Hephaestus Forge.</p></figcaption></figure>

## <mark style="color:purple;">Crafting</mark>

The Quantum Injector is forged via a **Tier 3 [Hephaestus Forge](hephaestus-forge/README.md) ritual**:

| Field                 | Value                                                                              |
| --------------------- | ---------------------------------------------------------------------------------- |
| **Forge Tier**        | Tier 3+                                                                            |
| **Main Ingredient**   | `1×` **Mundabitur Dust**                                                           |
| **Pedestal Inputs**   | `4×` **Quantum Core** *(shapeless: `1×` Rune + `1×` Flint + `1×` Mundabitur Dust)* |
| **Required Essences** | `5,000` Aureal, `50` Ectoplasm, `3,000` Blood, `1,060` Experience                  |

## <mark style="color:purple;">Setup & Behavior</mark>

1. Place the **Quantum Injector** within **4 blocks** of a **Hephaestus Forge** (for example, suspended above the Forge or adjacent to the base). Right-click it with an empty hand to unfold and animate it.

<figure><img src="../../../../.gitbook/assets/quantum_injector_idle.jpg" alt="Placed Quantum Injector above a Hephaestus Forge"><figcaption><p>A placed Quantum Injector above the Hephaestus Forge before unfolding.</p></figcaption></figure>
2. Place filled **[Essence Utrem Jars](../essences.md#utrem-jars)** anywhere within **8 blocks** of the Quantum Injector.
3. Whenever any essence bar in the Hephaestus Forge is not full, the Quantum Injector automatically finds the closest matching filled Utrem Jar and streams essence from the jar into the Forge:

| Property            | Value                                                    |
| ------------------- | -------------------------------------------------------- |
| **Forge Range**     | `4` blocks                                               |
| **Utrem Jar Range** | `8` blocks                                               |
| **Transfer Rate**   | `5` essence every `5` ticks (**20 essence / second**)    |
| **Essence Priority**| Aureal → Ectoplasm → Blood → Experience                  |

* Each active transfer displays a stream of essence particles traveling from the Utrem Jar to the Hephaestus Forge.
* When an Utrem Jar is completely emptied, it reverts into an empty Utrem Jar.
* The Quantum Injector is waterloggable and blast-resistant (`1200` explosion resistance).
