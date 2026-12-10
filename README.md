# Just Enough Items (JEI) — Horizon Port

A port of Just Enough Items (JEI) for Horizon (`v1.0.6`), built in Rust/WASM.

## Features
- **Item & Recipe Browser:** View vanilla, mod, and data pack items in a clean sidebar overlay *(mod compatibility may vary depending on how individual mods register their recipes and items)*.
- **Recipes & Uses:** Hover any item and press `R` to see how to craft it, or `U` to see what it's used in (including crafting, smelting, and smithing).
- **Mod Search (`@`) & Bookmarks:** Search items by name or filter by mod using `@modid`, and pin favorite items to your bookmarks list.
- **Recipe Transfer (`+`):** Automatically move ingredients into your crafting grid, with grid-size (`3x3` check) and missing-ingredient validation.
- **Cheat Mode:** Quick-give items directly when cheat mode is toggled on.

## Planned / Not Yet Implemented
- **Brewing Stand Recipes**
- **Fuel Sources** (furnace burn times and fuel tabs)
- **Anvil Recipes & Repair Costs**
- **Grid Layout Customization** (configuring max rows and columns on the right-side item list and left-side bookmarks panel)
- **Ingredient Highlighting** (double-clicking the search bar to highlight matching items in your open inventory and chests)

## Installation
1. Download `jei_horizon.hmod` from the [Releases](../../releases) page.
2. Drop it into your Horizon mods folder (`%APPDATA%\horizon\horizon-mods\`).
3. Launch Horizon and open your inventory!

## License
MIT — UNOFFICIAL port by **TameemZ**
