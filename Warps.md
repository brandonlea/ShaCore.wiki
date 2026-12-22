# Warps

Warps are places on your server that players can teleport to, such as spawn, the shop or the arena. Players reach them with a command or a menu.

**Requires [ShaCore](Installing).**

## Features

- `/warp <name>` to teleport, or `/warps` to open a menu
- A warp menu with pages, showing each warp's icon, world and location
- Any item as a warp's icon
- Optional permissions for each warp, with locked warps greyed out or hidden
- A teleport countdown that cancels if the player moves or takes damage
- Every message and all the menu text can be changed

## Installing

1. Install [ShaCore](Installing) 1.0.0 or newer.
2. Download `Warps-1.0.1.jar` from the [releases page](https://github.com/brandonlea/WarpModule/releases/latest).
3. Put it in **`plugins/ShaCore/modules/`**. Not in `plugins/`.
4. Restart the server.
5. Run `/sc modules` to check Warps is listed.

> **Use 1.0.1 or newer.** In 1.0.0, only operators can use `/warp`.

## Setting up your first warps

1. Stand where you want the warp, facing the way players should face when they arrive.
2. Run `/setwarp spawn`.
3. Hold an item to use as its icon, such as a compass, and run `/setwarpicon spawn`.
4. Do the same for your other warps, such as `/setwarp shop`.
5. Run `/warps` to see the menu.

To move a warp, stand in the new place and run `/setwarp` with the same name again.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/warp` | Opens the warp menu | `warps.use` |
| `/warp <name>` | Teleports to a warp | `warps.use` |
| `/warps` | Opens the warp menu | `warps.use` |
| `/setwarp <name>` | Creates a warp where you stand, or moves one | `warps.admin` |
| `/delwarp <name>` | Deletes a warp | `warps.admin` |
| `/setwarpicon <name>` | Uses the item in your hand as the warp's icon | `warps.admin` |

Warp names can use letters, numbers, `-` and `_`, up to 32 characters.

**Using EssentialsX or another plugin with `/warp`?** Both can be installed. Use `/warps:warp` for this module's command.

## Permissions

| Permission | Who has it | What it does |
|---|---|---|
| `warps.use` | Everyone | Use `/warp` and `/warps` |
| `warps.admin` | Operators | Create, move and delete warps, and use every locked warp |
| `warps.warp.<name>` | Operators | Use one warp, when per-warp permissions are on |
| `warps.warp.*` | Operators | Use every warp, when per-warp permissions are on |
| `warps.delay.bypass` | Operators | Teleport straight away, without the countdown |

To stop a rank using warps, set `warps.use` to `false` for it in your permissions plugin.

## Locking warps to ranks

You can make some warps only work for certain ranks, such as a VIP area.

1. Open `plugins/ShaCore/modules/Warps/config.yml`.
2. Set `per-warp` to `true`:

```yaml
permissions:
  per-warp: true
  hide-locked: false
```

3. Run `/sc reload`.
4. Give each rank the warps it can use. For example, with LuckPerms:

```
/lp group default permission set warps.warp.spawn true
/lp group default permission set warps.warp.shop true
/lp group vip permission set warps.warp.vip true
```

Now every warp needs its own permission. Players see warps they can't use as greyed out in the menu. To hide them instead, set `hide-locked: true`.

To give a rank every warp, use `warps.warp.*`.

## Config

The config is at `plugins/ShaCore/modules/Warps/config.yml`. Run `/sc reload` after changing it.

### Teleporting

| Setting | Default | What it does |
|---|---|---|
| `teleport.delay` | `3` | Seconds before teleporting. `0` teleports straight away |
| `teleport.cancel-on-move` | `true` | Cancels the teleport if the player walks to another block |
| `teleport.cancel-on-damage` | `true` | Cancels the teleport if the player gets hurt |
| `teleport.sound` | `entity.enderman.teleport` | The sound played on arrival. Leave it as `""` for no sound |

Looking around doesn't cancel the teleport, only walking away.

### Permissions

| Setting | Default | What it does |
|---|---|---|
| `permissions.per-warp` | `false` | Makes each warp need `warps.warp.<name>` |
| `permissions.hide-locked` | `false` | Hides warps a player can't use, instead of greying them out |

### Menu

| Setting | Default | What it does |
|---|---|---|
| `menu.title` | `&8Warps` | The menu's title |
| `menu.rows` | `6` | The menu's size, from 2 to 6 rows. The bottom row holds the page arrows |
| `menu.default-icon` | `ENDER_PEARL` | The icon for warps without their own |
| `menu.name`, `menu.lore` | | How each warp looks in the menu |
| `menu.locked-name`, `menu.locked-lore` | | How locked warps look |

The menu text can use `{warp}`, `{world}`, `{x}`, `{y}` and `{z}`.

### Messages

Every message is under `messages:`. The `prefix` is added to the start of each one. Change the prefix colour to match your server:

```yaml
messages:
  prefix: "&8[&bWarps&8] "
```

## Placeholder

| Placeholder | Shows |
|---|---|
| `%warp_count%` | How many warps the player can use |

Use it in any ShaCore menu.

## Using warps in your own menus

Add a button to any ShaCore menu with the action:

```
close; command:warps
```

Or send players straight to a warp:

```
close; command:warp spawn
```

## Where warps are saved

`plugins/ShaCore/modules/Warps/warps.yml`. Back it up with the rest of the ShaCore folder.

## Links

- [Download](https://github.com/brandonlea/WarpModule/releases/latest)
- [Source code](https://github.com/brandonlea/WarpModule)
- [Report a bug](https://github.com/brandonlea/WarpModule/issues)
