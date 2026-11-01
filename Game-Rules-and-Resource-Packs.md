# Game Rules and Resource Packs

## Game rules

| Game rule                     | Default | Effect                                                              |
|-------------------------------|---------|---------------------------------------------------------------------|
| `prixilium:allow_illness`     | `true`  | When off, a dying Virus (Alive) no longer makes you ill             |
| `prixilium:prixilium_expands` | `true`  | When off, Prixigrass stops spreading the virus on its own           |
| `prixilium:give_letter`       | `true`  | When off, players no longer receive the Letter on their first join  |

Example:

```
/gamerule prixilium:prixilium_expands false
/gamerule prixilium:allow_illness false
/gamerule prixilium:give_letter false
```

The Virus Reactor is not affected by `prixilium_expands`.

## Built-in resource packs

| Pack              | Notes                                                                                                                                                          |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Static Charms** | A **2D version of the charms**. It replaces the default Charm ★, ★★ and ★★★ textures (the normal charms are 3D). Enable it in *Options → Resource Packs* |
