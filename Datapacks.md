# Datapacks

Each info is enabled by an item tag and a block tag with the same name:

```
data/itemblockinfohud/tags/item/<info>.json
data/itemblockinfohud/tags/block/<info>.json
```

`<info>` is one of `cardinal_direction`, `position`, `depth`, `time`, `day`, `moon_phase`, `weather`, `biome`.

E.g. show the biome when carrying a map (`tags/item/biome.json`):
```json
{
  "values": [
    "minecraft:map",
    "minecraft:filled_map"
  ]
}
```

Use `"replace": true` to remove the default entries.

## Searchable containers
Items inside containers in the `itemblockinfohud:searchable_containers` item tag (by default only the bundle) also count. Only containers using the `minecraft:container` or `minecraft:bundle_contents` data components work.
