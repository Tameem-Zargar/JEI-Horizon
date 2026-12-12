# Just Enough Items — Horizon port (`jei_horizon`)

JEI for Horizon, as a native `.hmod`. Based on JEI by mezz (MIT); Horizon port by Nexus.

## In game

Made for **Horizon 22 Nov 2026 (`f1bb66f`)**: that build has the item panel but no recipe-page API,
so the mod draws JEI's recipe screen itself, over the open container.

| Do this | JEI does |
|---|---|
| Open any container | The item list appears on the right (JEI's 1.12 "classic" look), search bar at the bottom |
| **R** or left click on an item (list, inventory, recipe slot or bookmark) | Recipes that make it |
| **U** or right click | Recipes that use it (and, on a workstation, every recipe it makes) |
| Recipe screen | Category tabs on top (workstation icons), `<` `>` and the mouse wheel for pages, hover for name and "Recipe by" |
| **Backspace** or the ← button | Previous recipe page |
| **Esc** | Closes the recipe screen (a second Esc closes the container) |
| **+** beside a crafting recipe | Moves the ingredients into the open crafting grid (Shift: as many as fit) |
| **A** on an item | Bookmark it (column on the left); Shift+click a bookmark removes it |
| **Ctrl+O** | Hide / show the item list and bookmarks |
| Search | `name`, `@mod`, `#tooltip`, `$tag`, `&id`, `-not`, `"phrase"`, `a | b` |
| Wrench beside the search bar | Options > Mods: **Cheat Mode** (click gives the item, creative only), **Centered Search Bar** |

## Recipes from other mods

Other mods don't need to know about JEI. The mod reads every recipe type registered in the game (`minecraft:recipe_type`, then
`recipes_of_type`): vanilla's, every other mod's, and its own machine types. On the server side it
asks for all of them to be sent to the client (`datapack_sync`), so recipes from data packs and
`/reload` show up too, and removed ones disappear. A mod's own recipe type gets its own tab, with its
inputs, outputs, counts and processing time. Tags (including ones another mod adds to) are expanded by
the game and cycle in the slot.

## Limits

- Horizon's panel shows at most 8,192 items; past that, the list is cut.
- `#tooltip` search matches tooltip lines the game has already built (items you've hovered).
- Brewing recipes are code in vanilla, not recipe files, so they aren't listed yet.

## Build and test

This is a **wasm mod**: one build makes `mod.wasm`, and the game loads it sandboxed (no Rust compile in
the launcher, no exact-Nightly pin).

1. `cargo horizon-mod build --wasm` — compiles `src/` with Horizon's pinned Rust (1.99.1), writes
   `mod.wasm` and the `[wasm]` section, and packs `target/horizon-mod/jei_horizon.hmod`.
2. `cargo horizon-mod check target/horizon-mod/jei_horizon.hmod`
3. Copy the `.hmod` into the instance's mods folder.

`cargo test` (10 tests) runs the mod's hooks against a fake game client built on Horizon's own host
traits, with vanilla recipes plus another mod's crafting recipe and machine type, and records what the
recipe screen draws: search, R/U, clicks and keys on slots, tabs, pages, Back, Esc, "+", tag cycling,
bookmarks, cheat mode, Ctrl+O and a server recipe sync.

## Licence

MIT — `assets/jei_horizon/license.txt`, credits in `assets/jei_horizon/credits.md`.
