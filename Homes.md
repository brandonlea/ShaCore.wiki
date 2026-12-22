# Homes

Homes let players save places they want to come back to, such as their base or their farm, and teleport there with a command or a menu. You choose how many homes each rank can have.

**Requires [ShaCore](Installing).**

## Features

- `/sethome` and `/home`, with tab completion for the player's own homes
- A homes menu: left-click to teleport, shift-right-click to delete
- A confirm screen before deleting a home
- Home limits for each rank, such as 1 for players and 5 for VIPs
- A custom icon for each home
- A teleport countdown that cancels if the player moves or takes damage
- Worlds where homes can't be set
- Every message and all the menu text can be changed

## Installing

1. Install [ShaCore](Installing) 1.0.0 or newer.
2. Download `Homes-1.0.0.jar` from the [releases page](https://github.com/brandonlea/HomeModule/releases/latest).
3. Put it in **`plugins/ShaCore/modules/`**. Not in `plugins/`.
4. Restart the server.
5. Run `/sc modules` to check Homes is listed.

Every player can use homes straight away, with a limit of 1 home.

## How players use it

1. Stand somewhere and run `/sethome`. This saves a home called `home`.
2. Go somewhere else and run `/home` to get back.
3. With more homes allowed, name them: `/sethome farm`, `/sethome mine`.
4. Run `/homes` to see them all in a menu.

## Commands

All of these need `homes.use`, which every player has.

| Command | What it does |
|---|---|
| `/home` | Teleports to your only home, or opens the menu if you have more than one |
| `/home <name>` | Teleports to a home |
| `/homes` | Opens the homes menu |
| `/sethome` | Sets a home called `home` where you stand |
| `/sethome <name>` | Sets a home with that name, or moves it if it already exists |
| `/delhome <name>` | Deletes a home |
| `/sethomeicon <name>` | Uses the item in your hand as the home's icon in the menu |

Home names can use letters, numbers, `-` and `_`, up to 32 characters. Names don't care about capitals, so `Base` and `base` are the same home.

**Using EssentialsX or another plugin with `/home`?** Both can be installed. Use `/homes:home` for this module's command.

## The homes menu

| Click | Does |
|---|---|
| Left-click a home | Teleports to it |
| Shift-right-click a home | Asks if you're sure, then deletes it |

The book at the bottom shows how many homes you've used out of your limit.

## Permissions

| Permission | Who has it | What it does |
|---|---|---|
| `homes.use` | Everyone | Use all the homes commands |
| `homes.limit.<number>` | Nobody | How many homes the player can have |
| `homes.limit.unlimited` | Operators | No limit |
| `homes.delay.bypass` | Operators | Teleport straight away, without the countdown |

## Home limits

Players without a limit permission get `default-limit` from the config, which is `1`.

To give a rank more, give it `homes.limit.` and a number. For example, with LuckPerms:

```
/lp group vip permission set homes.limit.3 true
/lp group mvp permission set homes.limit.10 true
```

- **The highest number wins.** A player with both `homes.limit.3` and `homes.limit.10` can have 10.
- **Lowering a limit never deletes homes.** The player keeps them all, but can't set new ones until they're under the limit. Moving an existing home always works.
- `homes.limit.0` stops a rank setting any homes.

## Config

The config is at `plugins/ShaCore/modules/Homes/config.yml`. Run `/sc reload` after changing it.

### Homes

| Setting | Default | What it does |
|---|---|---|
| `homes.default-limit` | `1` | Homes for players without a limit permission |
| `homes.default-name` | `home` | The name used when a player runs `/sethome` with no name |
| `homes.disabled-worlds` | `[]` | Worlds where homes can't be set |

To block homes in some worlds:

```yaml
homes:
  disabled-worlds:
    - world_nether
    - pvp_arena
```

Homes that were already set there still work.

### Teleporting

| Setting | Default | What it does |
|---|---|---|
| `teleport.delay` | `3` | Seconds before teleporting. `0` teleports straight away |
| `teleport.cancel-on-move` | `true` | Cancels the teleport if the player walks to another block |
| `teleport.cancel-on-damage` | `true` | Cancels the teleport if the player gets hurt |
| `teleport.sound` | `entity.enderman.teleport` | The sound played on arrival. Leave it as `""` for no sound |

### Menu

| Setting | Default | What it does |
|---|---|---|
| `menu.title` | `&8Your homes` | The menu's title |
| `menu.rows` | `4` | The menu's size, from 2 to 6 rows. The bottom row holds the page arrows and the book |
| `menu.default-icon` | `RED_BED` | The icon for homes without their own |
| `menu.name`, `menu.lore` | | How each home looks |
| `menu.info-name`, `menu.info-lore` | | The book at the bottom. Can use `{count}` and `{limit}` |
| `menu.delete-title` | `&8Delete {home}?` | The title of the confirm screen |
| `menu.unlimited` | `unlimited` | What's shown as the limit for players with no limit |

Home names and lore can use `{home}`, `{world}`, `{x}`, `{y}` and `{z}`.

### Messages

Every message is under `messages:`. The `prefix` is added to the start of each one.

## Placeholders

| Placeholder | Shows |
|---|---|
| `%home_count%` | How many homes the player has |
| `%home_limit%` | How many homes they're allowed |

Use them in any ShaCore menu, such as a profile menu:

```yaml
    lore:
      - "&7Homes: &f%home_count%/%home_limit%"
```

## Using homes in your own menus

```
close; command:homes
```

## Where homes are saved

Homes are saved in each player's ShaCore file, `plugins/ShaCore/players/<uuid>.yml`. See [Player Data](Player-Data). To see a player's homes, open their file. `/sc player <name>` shows which modules have saved data for them.

## Links

- [Download](https://github.com/brandonlea/HomeModule/releases/latest)
- [Source code](https://github.com/brandonlea/HomeModule)
- [Report a bug](https://github.com/brandonlea/HomeModule/issues)
