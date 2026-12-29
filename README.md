# Kit Dock

The shared dock behind **First Aid Kit**, **Camping Kit** and **Fishing Kit** for WoW Forever.

With two or more kits installed, their buttons snap together on a small gold pin, open one at a time, and share one minimap button (the Kits chest). Every kit ships its own copy of `KitDock.lua`; the newest copy loaded wins (see `VERSION` at the top of the file), so a player can install any mix of kits.

A kit can also register as **edges only** (`edgesOnly = true`, like Warlock Kit): it snaps to the screen edges and shows in the shared Kits menu, but never joins the pin and other kits never merge with it.

## Top dock (v19)

A second, smaller dock sits at the top middle of the screen, tucked half off the top edge. Move the cursor over it and it slides down; move away and it tucks back. Drag a kit onto it (or use `/kitdock park <kit>`) to park the kit as a small button in the row; click the button to bring the kit out, and drag it off (or `/kitdock unpark <kit>`) to take it out of the dock. Every kit that can join the pin can park, and nothing changes until a kit is parked. Edges-only kits (Warlock Kit, Shaman Kit) are left out.

A kit can register an optional `Park(on)` function to hide or show its pinned slots while parked. Without it the kit is fanned upward, which sends its slots off the top of the screen. The dock only moves out of combat.

From v29 (with Kit Core v40) a kit in a tuck box opens and closes in combat where it sits. Kit Dock keeps where each boxed kit's buttons go in the box's row, as it was last laid out with no kit from the box open (`D.BoxSpots(key)`, offsets from the kit button), lists the other kits in a kit's box (`D.BoxMates(key)`), and catches the box up when a kit opens or closes in a fight (`D.CombatBox(key)`): the other kits go quiet, the box's kit icons, dividers and the kits' own frames in the row hide while it's open, and the open kit gets its glow. The box itself still only moves out of combat.

From v30 a fight starting lets go of whatever is being dragged (a kit, the pin or a box), right where it is (`D.FinishDrags`). Before, a kit or the pin still held as a fight started stayed stuck to the mouse until a reload.

From v31 where everything sits (the pin and the kits on it, the screen edges, the tuck boxes) is saved per character, in `KitDockDB.chars`, by the character's GUID (on Forever its name is only the first name, so it can't tell two apart). Before, the account had one layout, so a box made on one character was there on all of them. Each character already played with a kit starts from that shared layout, once; a new character starts afresh (with Kit Core v50). `D.DB()` is the character's layout; `D.SharedDB()` is what's still the account's (the shared minimap button). Every kit saves its own copy of `KitDockDB`, and a kit switched off on some characters has an old one, so as the copies load each character's newest layout is kept.

## How the kits use it

Each kit's `.pkgmeta` pulls this repository into `Libs/KitDock` when a release is built, pinned to a tag:

```yaml
externals:
  Libs/KitDock:
    url: https://github.com/Shukrat/KitDock
    tag: v18
```

and the kit's `.toc` loads `Libs\KitDock\KitDock.lua`.

The kit ships the art Kit Dock uses in its own `media` folder: `pin_dot`, `glow_ring`, `ring_prof_*` and, from v18, the Kits chest `kits_chest_32`, `_48`, `_64`, `_96` and `_128`.

## Releasing a new version

1. Raise `VERSION` in `KitDock.lua`.
2. Tag the commit `v<VERSION>` (e.g. `v18`) and push the tag.
3. In each kit, bump the `tag:` in `.pkgmeta` once you've tested it.

## Local development (Windows)

Clone this repository next to the kits (e.g. `C:\Users\Doug\Claude\KitDock`) and run `link-kits.bat` once. It links each kit's `Libs\KitDock` folder to this one with a directory junction, so every kit uses this copy in game and an edit here shows up in every kit.

## License

All rights reserved, see `LICENSE`. Releases before this change were MIT and stay MIT.
