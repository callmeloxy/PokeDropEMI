# Changelog

## 1.2.0

### Summary

Compatibility update for Cobblemon 1.6.1 and newer, including Cobblemon 1.7.x and 1.8.x, and first NeoForge release. This version also includes every improvement made since 1.0.0

### Fixed

- Fixed contextual `spawn_pool_world` drops replacing normal Cobblemon drops when the same item, amount and chance already exist
- Fixed items that drop normally incorrectly showing conditions such as `Only in the Nether`

### Added

- Added NeoForge 1.21.1 support, with the same PokeDrops EMI category as on Fabric
- Added automatic migration from the old `config/observed_drops/` folder

### Changed

- Extended compatibility to Cobblemon 1.6.1 and newer, including Cobblemon 1.7.x and 1.8.x
- Renamed the generated config folder to `config/PokeDropEMI/`
- Renamed the jar files to `pokedropemi-fabric-1.21.1-<version>.jar` and `pokedropemi-neoforge-1.21.1-<version>.jar`

### Improved

- Improved merging of normal and contextual drops: one icon per item, with contextual variants shown in the tooltip
- Improved display of `spawn_pool_world` conditions with clean labels for Nether, End, Overworld, weather, time of day, moon phase and structures
- Cleaned technical biome, dimension and tag values before showing them in tooltips

### Notes

- Tested in game with Cobblemon 1.6.1, 1.7.3 and 1.8.4
- Fabric requires Fabric Loader 0.16.9 or newer and Fabric API
- NeoForge requires NeoForge 21.1.66 or newer, Cobblemon 1.7.x and newer require NeoForge 21.1.182 or newer
- Mega Showdown remains optional, Tera Shard drops are still shown when it is installed

## 1.0.0

### Summary

First stable version of PokeDropEMI. Adds an EMI PokeDrops category for Cobblemon Pokémon drops

### Added

- Added the EMI `PokeDrops` category
- Added Pokémon to drops entries using Cobblemon runtime species and drop data
- Added translated Pokémon names
- Added support for contextual `spawn_pool_world` drops from local resources and datapacks
- Added optional Mega Showdown Tera Shard drops
- Added EMI `R` lookup from an item to its Pokémon entries
- Added clean FR/EN tooltips for quantity, chance and useful conditions

### Improved

- Replaced the generic category icon with a Cobblemon Poké Ball icon when available
- Hid the normal Cobblemon source text from tooltips to keep the UI cleaner
- Kept special conditions visible, such as Nether-only drops
- Removed EMI's misleading `Consumption chance` tooltip line
