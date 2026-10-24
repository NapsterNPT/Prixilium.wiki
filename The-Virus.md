# The Virus

Prixilium is a virus that spreads across the world and infects blocks. It can spread **naturally** from infected ground, or **instantly in an area** using a Virus Reactor.

## Getting the virus

- **Virus (Alive)** drops from **bats**, with a 25% chance.
- It has 100 HP, shown in its tooltip (green at 75 or more, yellow at 50 or more, gold at 25 or more, red below that).
- While it is in your inventory it loses 1 HP every 50 ticks (2.5 seconds), about 4 minutes in total.
- When it reaches 0 HP it becomes **Virus (Dead)**, and if the `allow_illness` game rule is on you catch **Illness** (see [Illness and Immunity](Illness-and-Immunity)).

So you have a limited time to use the Virus before it dies.

## Natural spread

**Prixigrass** and other infected blocks beside stone spread the virus using random ticks. Each time, it makes 128 attempts at random blocks within 2 blocks of itself (a 5×5×5 area).

| Original block                                                                   | Becomes              |
|----------------------------------------------------------------------------------|----------------------|
| Grass block, Podzol, Mycelium                                                    | **Prixigrass**       |
| Dirt, Coarse Dirt, Rooted Dirt                                                   | **Prixisoil**        |
| Short grass, ferns, bushes, dead bush, flowers, tall plants, pitcher plant, etc. | **Prixilium**        |
| Overworld and Nether logs                                                        | **Prixilium Log**    |
| Wood blocks                                                                      | **Prixilium Wood**   |
| Leaves, Nether Wart Block, Warped Wart Block                                     | **Prixilium Leaves** |

## Virus Reactor

The **Virus Reactor** spreads the virus instantly in a circle.

1. Craft a Virus Reactor (see [Blocks](Blocks)) and place it on convertible ground (grass, dirt, etc.).
2. Right-click it with a **Virus (Alive)** to insert it.
3. After a 5-second animation, the block under the reactor is converted.
4. The infection then grows ring by ring, one ring every 5 ticks, up to a **radius of 5 blocks**.

The reactor only converts ground blocks (grass-type to Prixigrass, dirt-type to Prixisoil). It does not convert plants or trees. Right-click with an empty hand to take an item back out.

### Finding a reactor in the Overworld

Small ruined **reactor structures** (built of deepslate bricks and stone bricks) generate in the Overworld. They come in three versions:

| Version      | Contains                         |
|--------------|----------------------------------|
| Full reactor | A ready-to-use **Virus Reactor** |
| Core only    | A **Reactor Core**               |
| Stand only   | A **Stand**                      |

They generate in forests, taigas, jungles, savannas, badlands, plains (including sunflower plains), meadows, cherry groves, groves, snowy plains and deserts, roughly one per 34×34 chunk region (never closer than 8 chunks to another). A Reactor Core plus a Stand can also be crafted into a Virus Reactor (see [Blocks](Blocks)).

## Stopping the virus

- **Shears:** right-click Prixigrass with shears to turn it back into a grass block. It drops a Prixilium item and damages the shears.
- **Game rule:** `/gamerule prixilium:prixilium_expands false` stops the natural spread. See [Game Rules and Resource Packs](Game-Rules-and-Resource-Packs).
- **Water:** the virus does not spread onto blocks that are in or underwater.
- **Burning:** Prixilium wood can be burned with flint and steel, giving the *Burned Prixilium* wood set (see [Blocks](Blocks)).

## Immune creatures

Bliko, Blockito, Airis, Rift and Rift Core are never slowed by Prixilium. See [Mobs](Mobs).
