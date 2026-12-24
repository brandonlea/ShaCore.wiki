# Commands and Permissions

`/shacore` and `/sc` are the same command. Everything on this page uses `/sc` because it's shorter.

**All ShaCore permissions are for operators by default.** Give them to other ranks with a permissions plugin such as LuckPerms.

## Main commands

| Command | Short | What it does | Permission |
|---|---|---|---|
| `/sc` | | Shows the help list | `shacore.admin` |
| `/sc reload` | `/sc rl` | Reloads messages, menus and modules | `shacore.admin.reload` |
| `/sc modules` | | Lists your modules and their versions | `shacore.admin.modules` |
| `/sc player <name>` | `/sc p` | Shows a player's saved data, even when they're offline | `shacore.admin.player` |
| `/sc debug` | | Shows modules, commands, menus, hooks, memory and versions. Useful when asking for help | `shacore.admin.debug` |

## Menu commands

| Command | What it does | Permission |
|---|---|---|
| `/sc menu` (or `/sc gui`) | Shows the menu commands | `shacore.admin.menu` |
| `/sc menu create <name> <type> [rows]` | Creates a menu and opens the editor | `shacore.admin.menu.create` |
| `/sc menu edit <name>` | Opens the editor for a menu | `shacore.admin.menu.edit` |
| `/sc menu title <name> <title>` | Changes a menu's title | `shacore.admin.menu.edit` |
| `/sc menu command <name> <command\|none>` | Sets the command players use to open a menu, or removes it | `shacore.admin.menu.edit` |
| `/sc menu require <name> [requirements\|none]` | Sets what players need to open a menu, or shows it | `shacore.admin.menu.edit` |
| `/sc menu open <name> [player]` | Opens a menu for you or another player | `shacore.admin.menu.open` |
| `/sc menu delete <name>` | Deletes a menu and its file | `shacore.admin.menu.delete` |
| `/sc menu list` | Lists every menu | `shacore.admin.menu` |

The menu types for `create` are listed on the [Menu Editor](Menu-Editor#menu-types) page.

## Region commands

See [Regions](Regions) for how to use them.

| Command | What it does | Permission |
|---|---|---|
| `/sc region wand` | Gives the wand for choosing two corners | `shacore.admin.region` |
| `/sc region create <name> [selected\|full]` | Saves your selection. `full` covers every height | `shacore.admin.region.create` |
| `/sc region redefine <name> [selected\|full]` | Moves or resizes a region to your selection, keeping its settings | `shacore.admin.region.redefine` |
| `/sc region edit [name]` | Opens the region editor, or a list of every region | `shacore.admin.region.edit` |
| `/sc region enter <name> [actions\|none]` | Sets what happens when players walk in, or shows it | `shacore.admin.region.actions` |
| `/sc region leave <name> [actions\|none]` | The same for when they walk out | `shacore.admin.region.actions` |
| `/sc region show [name] [seconds]` | Shows a region's outline, or the one you're in | `shacore.admin.region` |
| `/sc region hide` | Hides the outlines you can see | `shacore.admin.region` |
| `/sc region delete <name>` | Deletes a region | `shacore.admin.region.delete` |
| `/sc region list` | Lists every region | `shacore.admin.region` |

## Item commands

These change the item in your main hand. See the [Item Editor](Item-Editor) for more.

| Command | Short | What it does |
|---|---|---|
| `/sc item` | `/sc i` | Opens the item editor menu |
| `/sc item name <name>` | | Renames the item. Use `none` to reset it |
| `/sc item lore add <text>` | | Adds a lore line |
| `/sc item lore set <line> <text>` | | Replaces a lore line. Line 1 is the top |
| `/sc item lore remove <line>` | | Removes a lore line |
| `/sc item lore clear` | | Removes all lore |
| `/sc item enchant <enchantment> <level>` | | Sets an enchantment. Level `0` removes it |
| `/sc item glow` | | Turns the enchanted glow on or off |
| `/sc item unbreakable` | | Turns unbreakable on or off |

All item commands need `shacore.admin.item`.

## Other permissions

| Permission | What it does |
|---|---|
| `shacore.cooldown.bypass` | Skips command and menu cooldowns |

## How the permissions stack

Each command also needs the permissions of the commands before it. For example, `/sc menu create` needs all three of these:

```
shacore.admin
shacore.admin.menu
shacore.admin.menu.create
```

### Example: let builders make menus

With LuckPerms:

```
/lp group builder permission set shacore.admin true
/lp group builder permission set shacore.admin.menu true
/lp group builder permission set shacore.admin.menu.create true
/lp group builder permission set shacore.admin.menu.edit true
/lp group builder permission set shacore.admin.menu.open true
/lp group builder permission set shacore.admin.item true
```

They can now create, edit and open menus and edit items, but can't delete menus or reload ShaCore.

## Module commands

Each module has its own commands and permissions:
- [Warps commands](Warps#commands)
- [Homes commands](Homes#commands)
- [Kits commands](Kits#commands)

If another plugin uses the same command name, put the module's name in front. For example, `/warps:warp` or `/homes:home`. ShaCore warns in the console at startup when this happens, and tells you how to fix it with EssentialsX.
