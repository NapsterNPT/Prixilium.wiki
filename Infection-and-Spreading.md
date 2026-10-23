# Infection & Spreading

---

## How It Spreads

- **Spread Range:** Scans up to **128** nearby positions within a **±2 block** radius
- **Spread Condition:** Controlled by the `prixilium:prixilium_expands` game rule (enabled by default)
- **Trigger:** Random block ticks on spreadable Prixilium blocks

---

## Convertible Blocks

Prixilium can convert various blocks based on the following tags:

| Tag | Converts Into |
| :-- | :-- |
| `prixilium:prixilium_convertible` | Various Prixilium plant/decorative blocks |
| `prixilium:prixigrass_convertible` | Becomes [Prixigrass](Plants-and-Terrain) |
| `prixilium:prixisoil_convertible` | Becomes [Prixisoil](Plants-and-Terrain) |
| `prixilium:prixilium_log_convertible` | Becomes corrupted log variants |
| `prixilium:prixilium_wood_convertible` | Becomes corrupted wood variants |
| `prixilium:prixilium_leaves_convertible` | Becomes [Prixilium Leaves](Plants-and-Terrain) |

In general, exposed grass converts to Prixigrass, and exposed dirt converts to Prixisoil as the infection spreads across terrain.

---

## Curing Infection

There are a few ways to interact with or reverse the spread: 

| Method | Result |
| :-- | :-- |
| **Shears on Grass** | Grass blocks infected by Prixilium can be cured with shears, dropping a Prixilium item in the process |
| **Flint & Steel on Wood** | Igniting Prixilium wood with flint & steel turns it into its **Burned Prixilium** variant via the `BurnableBlock` mechanic |
| **Game Rule Control** | Disable `prixilium:prixilium_expands` to completely stop the spread|

---

## Virus Reactor

The **Virus Reactor** is a powerful block that actively starts the infection spread on the Overworld. To trigger it, you have to put the virus in it. 

---

## Game Rules

Prixilium adds two custom game rules to control its mechanics: 

| Game Rule | Default | Category | Description |
| :-- | :-- | :-- | :-- |
| `prixilium:prixilium_expands` | `true` | UPDATES | Controls whether Prixilium spreads naturally via random ticks and reactor mechanics |
| `prixilium:allow_illness` | `true` | PLAYER | Controls whether the [Illness](Illness-System) effect can be applied to players |

---

**Next:** [Illness System](Illness-System) - Learn about the Virus item and the Illness effect.