---
description: Learn how to fill vanilla Cauldrons with Essence to infuse and transform items in Forbidden & Arcanus.
---

# Essence Cauldron

Vanilla **Cauldrons** can be filled with any of the four [Essences](hephaestus-forge/essence-providers.md) (**Aureal**, **Ectoplasm**, **Blood**, or **Experience**) to transform dropped items into magical plants and saplings.

<figure><img src="../../../../.gitbook/assets/essence_cauldrons.jpg" alt="Essence Cauldrons filled with Blood, Aureal, Ectoplasm, and Experience"><figcaption><p>Cauldrons filled with Blood, Aureal (showing its floating amount label), Ectoplasm, and Experience.</p></figcaption></figure>

## <mark style="color:purple;">Creating & Filling</mark>

* Right-click an empty vanilla **Cauldron** with any essence-providing item (such as an **Aureal Bottle**, **Soul Extractor**, **Ectoplasm Bottle**, **Blood Test Tube**, **Condensed Experience**, or a filled **Utrem Jar**) to turn it into an **Essence Cauldron** holding that essence type.
* Each Essence Cauldron holds up to **3,000** units of a single essence type. You can keep adding more of the same essence until it is full.
* Looking directly at a filled Essence Cauldron displays a floating in-world label showing its essence type and stored amount.
* Once its stored essence reaches `0`, the block reverts back to a normal empty **Cauldron**.

## <mark style="color:purple;">Item Transformation</mark>

Drop compatible items directly into a filled Essence Cauldron. As long as enough essence is stored, items resting inside the cauldron are transformed one at a time and popped upward, consuming the required essence.

### Built-in Transformations

| Input Item                                       | Required Essence   | Result                |
| ------------------------------------------------ | ------------------ | --------------------- |
| Oak Sapling or Birch Sapling                     | `58` **Aureal**    | **Aurum Sapling**     |
| Blue Orchid                                      | `65` **Aureal**    | **Yellow Orchid**     |
| Brown Mushroom or Red Mushroom                   | `84` **Aureal**    | **Fungyss**           |
| Dead Bush, Dark Oak Sapling, or Pale Oak Sapling | `76` **Ectoplasm** | **Growing Edelwood**  |

{% hint style="info" %}
Pack developers can add custom cauldron transformations via data packs — see the [Essence Transformations Datapack Guide](../datapack-guide/essence-transformations.md).
{% endhint %}

## <mark style="color:purple;">Redstone</mark>

An Essence Cauldron outputs a **Redstone Comparator** signal from `0` to `15` based on how full it is (`ceil(fillPercentage × 15)`).
