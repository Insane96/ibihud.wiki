# Enabling Infos

An info is shown if **any** of these is true:

1. **The item is in the player's inventory**: any slot, including hotbar, armor and offhand slots.
2. **The item is inside a searchable container in the player's inventory**, e.g. a compass inside a bundle.
3. **The player is looking at an item frame (or glow item frame) holding the item**, e.g. a clock in an item frame on a wall.
4. **The player is looking at a block that enables the info**, e.g. Supplementaries' clock block for the time.

"Item" means an item in the info's item tag, and "block" a block in the info's block tag. See [[Infos]] for the defaults and [[Datapacks]] to change them.

## Searchable containers
Items in the `itemblockinfohud:searchable_containers` item tag are searched for items that enable infos. By default the tag contains only `minecraft:bundle`.

Notes:
* Only containers that store their contents in the `minecraft:container` (e.g. shulker boxes as items) or `minecraft:bundle_contents` data components are supported. Containers from other mods that store their items differently (e.g. many backpacks) can't be searched even if added to the tag.
* Containers in any inventory slot are searched, including the offhand.
* Containers inside containers aren't searched: a compass in a bundle inside a shulker box doesn't count.

## Looking at item frames and blocks
The looked-at item frame or block is the one targeted by the crosshair, so the reach is the same as for interacting with blocks and entities.
