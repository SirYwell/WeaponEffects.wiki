All available commands are listed and explained here.

`<arg>` means that `arg` is a required argument.

`[arg]` means that `arg` is an optional argument.


Permissions for commands are `weaponeffects.command.<sub>` where `sub` is a sub-command like `add`.

#### `/weaponeffects add <type> <duration> [amplifier] [ambient] [particles] [icon]`

Adds the specific effect to the item in your hand.
* `type`: The name of the effect type.
* `duration`: The duration (in seconds) the effect should last (even when the item was dropped).
* `amplifier`: The power of the effect (like Jump II).
* `ambient`: Whether the effect should have ambient.
* `particles`: Whether the effect should produces particles.
* `icon`: Whether the icon of the effect is shown to the player.

#### `/weaponeffects help [search]`

Shows help related to the command.
* `search`: A specific topic you're looking for (e.g. `add`).

#### `/weaponeffects remove <type>`

Removes the specified effect from the item in your hand.
* `type`: The name effect of the effect type to remove.

#### `/weaponeffects removeall`

Removes all effects from the item in your hand.