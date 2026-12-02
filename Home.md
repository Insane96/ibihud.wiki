# Item & Block Info Hud

Shows infos on the top left of the screen when you carry certain items (also inside a bundle), look at an item frame holding one of them, or look at certain blocks.

Requires [InsaneLib](https://modrinth.com/mod/insanelib) and must be installed **on both client and server**: without it on the server no info is shown and a warning appears in chat.

## Infos
| Info | Items | Blocks |
|---|---|---|
| Cardinal direction | Compass | |
| Position | Compass | |
| Altitude | Supplementaries' Altimeter, Caverns & Chasms' Depth Gauge | |
| Time | Clock | Supplementaries' Clock Block |
| Day | Clock | Supplementaries' Clock Block |
| Moon phase | Clock | Supplementaries' Clock Block |
| Weather | | Supplementaries' Wind Vane |
| Biome | Insane's Survival Overhaul's Sextant | |

* **Day** counts the days since the world was created, sleeping and `/time` don't change it.
* **Weather** is hidden in dimensions without a sky.
* **Biome** has no vanilla item or block: without Insane's Survival Overhaul it can be enabled with a datapack.

Each info can be hidden in the client config. Which items and blocks enable them can be changed with a [[datapack|Datapacks]].
