# Datapacks

Which items and blocks enable each info is decided only by tags. Each info has an item tag and a block tag with the same id as the info (see [[Infos]] for the list):

```
data/itemblockinfohud/tags/item/<info>.json
data/itemblockinfohud/tags/block/<info>.json
```

E.g. `data/itemblockinfohud/tags/item/time.json` contains the items that enable the time.

Tags are loaded on the server and synced to clients, so a datapack only needs to be on the server (or in the world's `datapacks` folder in singleplayer).

## Examples

### Adding an item
Show the biome when carrying a map (`data/itemblockinfohud/tags/item/biome.json`):
```json
{
  "values": [
    "minecraft:map",
    "minecraft:filled_map"
  ]
}
```

### Adding a block
Show the time when looking at a daylight detector (`data/itemblockinfohud/tags/block/time.json`):
```json
{
  "values": [
    "minecraft:daylight_detector"
  ]
}
```

### Adding an item from another mod
Use `"required": false` so the tag doesn't fail to load when that mod isn't installed:
```json
{
  "values": [
    { "id": "somemod:barometer", "required": false }
  ]
}
```

### Removing the defaults
Use `"replace": true` to replace the default entries instead of adding to them. E.g. the compass no longer shows the coordinates, only a recovery compass does (`data/itemblockinfohud/tags/item/position.json`):
```json
{
  "replace": true,
  "values": [
    "minecraft:recovery_compass"
  ]
}
```

To disable an info for everyone, replace both its item and block tags with an empty list:
```json
{
  "replace": true,
  "values": []
}
```

### Searchable containers
Items inside containers in the `itemblockinfohud:searchable_containers` item tag also enable infos. E.g. to search shulker boxes too (`data/itemblockinfohud/tags/item/searchable_containers.json`):
```json
{
  "values": [
    "#minecraft:shulker_boxes"
  ]
}
```
Only containers using the `minecraft:container` or `minecraft:bundle_contents` data components work, see [[Enabling Infos]].

## Migrating from 1.0
Before 1.1.0.0 tags were in a `hud/` folder (e.g. `itemblockinfohud:hud/time`). Move them to `itemblockinfohud:time`.
