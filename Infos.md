# Infos

Each info has an id (`itemblockinfohud:<name>`), which is also the name of the item tag and of the block tag that enable it (see [[Datapacks]]).

Infos are shown on the top left of the screen in the order of the table below, one under the other. Some infos can be enabled by the same item (e.g. the compass enables both the cardinal direction and the position).

| Id | Shows | Default items | Default blocks |
|---|---|---|---|
| `cardinal_direction` | The direction the player is facing (8 directions, e.g. `North West`) | `minecraft:compass` | |
| `position` | The player's coordinates (`X: 12, Y: 64, Z: -340`) | `minecraft:compass` | |
| `depth` | The player's altitude (`Altitude: 64`) | `supplementaries:altimeter`, `caverns_and_chasms:depth_gauge` | |
| `time` | The time of day in 24h format (`13:45`) | `minecraft:clock` | `supplementaries:clock_block` |
| `day` | The number of days passed (`Day: 12`) | `minecraft:clock` | `supplementaries:clock_block` |
| `moon_phase` | The current moon phase (`Moon: Waxing Crescent`) | `minecraft:clock` | `supplementaries:clock_block` |
| `weather` | The current weather (`Clear`, `Cloudy`, `Rain`, `Snow`, `Thunderstorm`) | | `supplementaries:wind_vane` |
| `biome` | The name of the biome the player is in | | |

Entries from other mods are optional: they're only used if that mod is installed.

## Notes
* **Day** counts the days passed, starting from 1, based on the time of day: it advances when sleeping through the night and follows `/time add`. `/time set` sets the time of day itself, so e.g. `/time set day` brings the counter back to Day 1.
* **Weather** takes into account the biome the player is in: it shows `Cloudy` instead of `Rain` in biomes where it doesn't rain (e.g. deserts) and `Snow` in cold biomes. A thunderstorm always shows as `Thunderstorm`. Weather isn't shown at all in dimensions without a sky (e.g. the Nether and the End).
* **Weather** without Supplementaries has no default item or block.
* **Biome** has no default item or block. It can be enabled with a datapack (see [[Datapacks]]) or by mods/modpacks that add entries to its tags.
* The HUD is hidden when the debug screen (F3) is open or the GUI is hidden (F1).
* Each info can be hidden client-side, see [[Configuration]].
