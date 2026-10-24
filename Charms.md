# Charms

Charms are special items with a power. Each kind comes in three tiers, written with stars: **★**, **★★** and **★★★**. Most uses cost 1 durability.

Charms are made in three steps: craft a default **Charm ★**, **specialize** it into a kind, and **upgrade** it to a higher tier.

## 1. The default Charm

| Recipe  |                                                                                      |
|---------|--------------------------------------------------------------------------------------|
| Pattern | 4 **Emerald** (top, left, right, bottom) and 4 **Prixilium** (corners), center empty |

The default **Charm** (★, ★★, ★★★) has no power by itself.

## 2. Specializing a charm

Put a default Charm in the middle of a crafting table, with the ingredients around it. The charm used must be the **same tier** as the result you want (a Charm ★★ gives a ★★ charm).

| Charm                  | Recipe (C = the default charm)                                                                                                |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Container Charm**    | 4 **Chests** around C (top, left, right, bottom)                                                                              |
| **Stasis Charm**       | **Clock** (top), 2 **Ender Pearls** (left, right), **Compass** (bottom) around C                                              |
| **Regeneration Charm** | **Ghast Tear** (top), 2 **Cooked Beef** (left, right), **Pufferfish** (bottom) around C                                       |
| **Postmortal Charm**   | **Totem of Undying** + C                                                                                                      |
| **Stopwatch Charm**    | 4 **Clocks** around C                                                                                                         |
| **Immunity Charm**     | 4 **Turtle Helmets** around C                                                                                                 |
| **Sonic Boom Charm**   | **Echo Shard** (top), 2 **Echo Shards** (left, right), bottom row: **Sculk Catalyst**, **Sculk Shrieker**, **Sculk Catalyst** |
| **Wither Charm**       | **Wither Skeleton Skull** (top), 2 **Wither Roses** (left, right), bottom row: 3 **Soul Sand** or 3 **Soul Soil**             |

## 3. Upgrading a charm

This works for the default Charm and for every specialized charm.

| Upgrade       | Recipe                                                                               |
|---------------|--------------------------------------------------------------------------------------|
| ★ → ★★     | The charm in the center, surrounded by **8 Amethyst Shards**                         |
| ★★ → ★★★ | The ★★ charm in the center, with **4 Netherite Ingots** (top, left, right, bottom) |

## What each charm does

| Charm                  | What it does                                                     | ★     | ★★   | ★★★ |
|------------------------|------------------------------------------------------------------|--------|--------|--------|
| **Container Charm**    | Gives you extra inventory space                                  | size 1 | size 3 | size 6 |
| **Stasis Charm**       | Lets you set a stasis chamber                                    | –      | –      | –      |
| **Regeneration Charm** | Regenerates hearts, hunger and oxygen                            | –      | –      | –      |
| **Postmortal Charm**   | Saves you from death                                             | –      | –      | –      |
| **Stopwatch Charm**    | Stops time around the world                                      | 5 s    | 15 s   | 30 s   |
| **Immunity Charm**     | Gives you Resistance V (full damage reduction)                   | 5 s    | 15 s   | 30 s   |
| **Sonic Boom Charm**   | Fires a Sonic Boom beam, range 30 blocks, 5 s cooldown           | 5 dmg  | 10 dmg | 15 dmg |
| **Wither Charm**       | Fires a beam that gives Wither II, range 30 blocks, 5 s cooldown | 10 s   | 15 s   | 20 s   |

## Obelisk of Charms

The **Obelisk of Charms** is a block with a charm slot, a fuel slot and an output slot. Right-click it to open its screen. It burns fuel to process a charm over time. Based on the code:

|                   |                                                                                                                                                                                        |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Processing time   | 200 ticks (★), 300 ticks (★★), 400 ticks (★★★)                                                                                                                                   |
| Fuel              | **Bottle o' Enchanting** burns for 200 ticks. There is also a "long fuel" slot type (400 ticks), but no item is in it yet                                                              |
| Result            | The charm comes out with 1 less damage (repaired by 1 durability)                                                                                                                      |
| Repairable charms | Every specialized charm **except the Container Charm** (Stasis, Regeneration, Postmortal, Stopwatch, Immunity, Sonic Boom and Wither, all tiers). The default Charm cannot be repaired |
| How to get it     | There is **no crafting recipe** and it is not found in any generated structure, so it is currently obtainable only with commands or in Creative                                        |

