# Wrenchables

"I want to use the wrench on my things, it's that simple."

Simple transformation tweaks to vanilla objects, adds rotation interaction and specialized tuning tools.

## Features

- Tuning Wrench: swaps a vanilla crate with a rotatable crate variant and back, keeping its contents
- Rotate crates in fine steps using the Tuning Wrench
- Firewood and aged firewood are displayed as stackable piles inside rotatable crates
- Dry Grass and similar items are shown as a fill level inside rotatable crates, also when the crate is tipped over. Items from other mods using the same display style are supported as well.

## Crafting

Place a vanilla wrench into the crafting grid to get the Tuning Wrench of the same metal. Place the Tuning Wrench into the crafting grid to get the vanilla wrench back.

## Controls

- [Ctrl] + [Right-click] on a rotatable crate: rotate it
- [Ctrl] + [Shift] + [Right-click] on a crate: swap between vanilla and rotatable variant

## Configuration

The config file wrenchables-config.json is created on first start. Adjust values to your liking, the mod will clean up nonsensical values so you needn't worry about that.

- FinerStepsMultiplier: rotation step as a fraction of 90 degrees (default value is 0.25 = 22.5 degrees)
- AmountFullAllowedBlockRotations: full turns allowed before the crate tips onto its side (default value is 1).

## Known Issues

- Some item types look odd or don't show up at all inside rotatable crates, for example Hay Bales.
- Open vanilla crates may show "?" blocks for items that vanilla would normally display with a closed lid. This is caused by a setting conflict, is purely visual and should not affect gameplay. Rotatable crates are not affected.

## License

All Rights Reserved, see the LICENSE file for usage permissions.

---

# [Update-Changelog]:

### Version 1.0.2

- Crates tipped onto their side now show the front of their contents. Items displayed as a flat fill level (e.g. Dry Grass) previously left the open side looking empty.

### Version 1.0.1

- Moved logging to Debug file. Stability tested successfully.

### Version 1.0.0

- Initial release.

  #### Modder info

  - This mod uses a command called ".checkitem" - should this cause issues, please report error logs under Issues.

  #### Currently supported:

  - Vanilla Crate (+ (Aged)Firewood)

End of file.
