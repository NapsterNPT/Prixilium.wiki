# Installation

## Requirements

| Requirement                                          | Version                            |
|------------------------------------------------------|------------------------------------|
| Minecraft                                            | 1.21.11                            |
| [Fabric Loader](https://fabricmc.net/use/installer/) | 0.19.3 or newer                    |
| [Fabric API](https://modrinth.com/mod/fabric-api)    | Required (any version for 1.21.11) |
| Java                                                 | 21 or newer                        |

The mod works on both client and server (`environment: *`), so install it on both sides for multiplayer.

## Steps

1. Install Fabric Loader for Minecraft 1.21.11 with the Fabric installer.
2. Download **Fabric API** and put it in your `mods` folder.
3. Download Prixilium from an **official source**:
   - [Modrinth](https://modrinth.com/mod/prixilium)
   - [GitHub Releases](https://github.com/NapsterNPT/prixilium/releases/)
4. Put the Prixilium `.jar` into your `mods` folder:
   - Windows: `%appdata%\.minecraft\mods`
   - macOS: `~/Library/Application Support/minecraft/mods`
   - Linux: `~/.minecraft/mods`
5. Start Minecraft with the Fabric profile.

> Downloads from any other website are unofficial and not supported.

## Optional built-in resource pack

The mod ships a **Static Charms** resource pack, which you can enable in *Options → Resource Packs*. See [Game Rules and Resource Packs](Game-Rules-and-Resource-Packs).

## Updating and uninstalling

Replace or remove the Prixilium `.jar` in your `mods` folder. Back up your world first: the mod adds blocks, entities and a custom dimension, which may be lost or become missing if you remove it from an existing world.
