# Menus in YAML

Every menu is a file in `plugins/ShaCore/menus/`. Menus you build in game are saved there too, so you can mix both: build the layout in game, then fine-tune the file.

After changing a file, run `/sc reload` to load it. New files are picked up the same way.

> **New to YAML?** Indents must be **spaces, not tabs**, and they must line up. Put text in quotes when it has `&`, `%` or `:` in it. If a menu won't load, paste the file into a YAML checker such as yamlchecker.com.

## A simple menu

```yaml
title: "&8Shop"
type: chest
rows: 3
items:
  sword:
    slot: 11
    material: DIAMOND_SWORD
    name: "&bDiamond Sword"
    lore:
      - "&7Click to buy"
    actions:
      - "command:shop buy sword"
  close:
    slot: 22
    material: BARRIER
    name: "&cClose"
    actions:
      - "close"
```

## Menu settings

| Setting | What it does |
|---|---|
| `title` | The title at the top. Colour codes and placeholders work |
| `type` | The menu type, such as `chest` or `hopper`. See [menu types](Menu-Editor#menu-types) |
| `rows` | For `chest` menus, 1 to 6 |
| `command` | A command players can use to open the menu, such as `shop` for `/shop`. See [Opening a menu with a command](#opening-a-menu-with-a-command) |
| `aliases` | Other names for the command, such as `[store, market]` |
| `permission` | The permission a player needs to open the menu. Leave it out to let everyone open it |
| `requirements` | What players need to open the menu. See [requirements](#to-open-a-whole-menu) |
| `items` | The items. Each one has a name you choose, such as `sword` or `close` |

## Opening a menu with a command

`/sc menu open` is only for admins. To let players open a menu, add a `command` to the top of its file, next to `title`:

```yaml
title: "&8Shop"
command: shop
aliases: [store, market]
permission: server.shop
rows: 3
```

Run `/sc reload`, and players can now type `/shop`, `/store` or `/market`.

- `command` and `aliases` can use lowercase letters, numbers, `-` and `_`, up to 32 characters.
- With `permission`, players without it get the "You don't have permission" message (`menu-locked` in `messages.yml`). Without it, everyone can open the menu.
- The permission is also checked when another menu opens this one with `open:`. Admins using `/sc menu open` skip it.
- If another plugin already has the command, ShaCore warns in the console and the menu opens with `/shacore:shop` instead. Pick another name, or put the other plugin's command first in its own config.
- Two menus can't use the same command. The second one is skipped, with a warning in the console.

You can also set the command in game with `/sc menu command shop shop`. See [Menu Editor](Menu-Editor#letting-players-open-a-menu).

## Item settings

| Setting | What it does |
|---|---|
| `slot` | Where it goes. Slots start at `0` in the top left. Each row has 9 slots, so the second row starts at `9` |
| `material` | The item, such as `DIAMOND_SWORD`. Use the [Spigot material names](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) |
| `name` | The item's name |
| `lore` | Lines under the name |
| `actions` | What happens when it's clicked |
| `permission` | A permission needed to use it |
| `locked` | The item shown to players without the permission |
| `requirements` | What the player needs before the actions run. See [requirements](#requirements) |
| `deny` | Actions to run when a requirement fails |
| `hide-locked` | `true` hides the item from players without the permission |
| `cooldown` | Seconds before the same player can click it again |

Items with enchantments or other special data are saved under `item:` instead of `material`, `name` and `lore`. Leave those as they are, or edit them in game.

### Finding slot numbers

For a chest menu:

```
 0  1  2  3  4  5  6  7  8
 9 10 11 12 13 14 15 16 17
18 19 20 21 22 23 24 25 26
27 28 29 30 31 32 33 34 35
36 37 38 39 40 41 42 43 44
45 46 47 48 49 50 51 52 53
```

The middle of a 3-row menu is slot `13`.

## Actions

| Action | What it does |
|---|---|
| `close` | Closes the menu |
| `command:<command>` | Runs a command as the player |
| `open:<menu>` | Opens another menu |
| `message:<text>` | Sends the player a message |
| `title:<title>` or `title:<title> \| <subtitle>` | Shows a big title in the middle of the screen |
| `actionbar:<text>` | Shows text above the hotbar |
| `sound:<sound> [volume] [pitch]` | Plays a sound to the player, such as `sound:entity.player.levelup` |
| `give-item:<material> [amount]` | Gives plain items, such as `give-item:DIAMOND 2`. What doesn't fit is dropped at their feet |
| `sell:<material> <price each> [most]` | Buys the items the player is carrying, such as `sell:COAL 2`. Renamed and enchanted items are left alone (needs Vault) |
| `console:<command>` | Runs a command from the console. Use `%player%` for the player's name |
| `give-money:<amount>` | Gives the player money (needs Vault) |
| `take-money:<amount>` | Takes money without checking they have enough (needs Vault) |
| `confirm` or `confirm:<title>` | Opens an "Are you sure?" menu. The actions after it only run if they click Confirm |

> `command:` runs as the player, so they need permission for it. **`console:` doesn't check permissions**, so put requirements before it, and never use an anvil menu's `{input}` in it.

Actions run from top to bottom:

```yaml
  creative:
    slot: 13
    material: GRASS_BLOCK
    name: "&aCreative mode"
    actions:
      - "close"
      - "command:gamemode creative"
      - "message:&aYou're in creative mode"
```

You can also write them on one line, separated by `;`:

```yaml
    action: "close; command:gamemode creative"
```

## Click types

Use these instead of, or as well as, `actions`:

| Setting | Runs on |
|---|---|
| `left-actions` | Left-click |
| `right-actions` | Right-click |
| `shift-left-actions` | Shift and left-click |
| `shift-right-actions` | Shift and right-click |
| `actions` | Any click that doesn't have its own list |

```yaml
  sword:
    slot: 11
    material: DIAMOND_SWORD
    name: "&bDiamond Sword"
    lore:
      - "&7Left-click to buy 1"
      - "&7Shift-left-click to buy 64"
    left-actions:
      - "command:shop buy sword 1"
    shift-left-actions:
      - "command:shop buy sword 64"
    actions:
      - "message:&cUse left-click to buy."
```

## Permissions

Only players with the permission can use the item. Everyone else sees a grey "Locked" pane, or your own `locked` item:

```yaml
  kit:
    slot: 13
    material: CHEST
    name: "&6VIP Kit"
    permission: "vip.kit"
    actions:
      - "command:kit vip"
    locked:
      material: BARRIER
      name: "&cVIP only"
      lore:
        - "&7Buy VIP to unlock this kit"
```

To hide the item completely from players without the permission, add:

```yaml
    hide-locked: true
```

## Requirements

Lock an item until the player has a rank, a level, money or items. **All** of its `requirements` must pass before its actions run:

```yaml
  mine-b:
    slot: 12
    material: IRON_PICKAXE
    name: "&fMine B"
    lore:
      - "&7You need:"
      - "{requirements}"
    requirements:
      - "has-permission:rank.miner | Miner rank"
      - "check:%mine_level% >= 10 | Mine level 10"
      - "pay:500"
    deny:
      - "message:&cMine B is still locked."
    actions:
      - "command:warp mine-b"
```

| Requirement | Passes if |
|---|---|
| `has-permission:<permission>` | The player has the permission |
| `has-money:<amount>` | They have at least that much money |
| `pay:<amount>` | They can afford it. The money is taken |
| `has-level:<level>` | They have at least that many XP levels |
| `has-item:<material> [amount]` | They're carrying the items, such as `has-item:DIAMOND 2` |
| `take-item:<material> [amount]` | They're carrying the items. The items are taken |
| `check:<value> >= <value>` | The comparison is true. You can use `>=`, `<=`, `>`, `<`, `=` and `!=`, and any placeholder |

- **Labels:** the text after ` | ` is what players see instead of the requirement itself.
- **`{requirements}`** on its own lore line shows each requirement with a tick or a cross.
- **`deny`** runs when a requirement fails. Without it, the player is told the first thing they're missing.
- **`locked`** items also show while something is missing, as in [permissions](#permissions).
- Money and items are only taken once everything passes.
- Only plain items count, not renamed or enchanted ones.
- `%mine_level%` is only an example. It needs a plugin that provides that placeholder.

In the [Menu Editor](Menu-Editor), press **Q** on an item to set its requirements, and **Ctrl+Q** to set `deny`.

### In an action list

Requirements also work between actions, without labels. If one fails, **the actions after it don't run**:

```yaml
    actions:
      - "confirm:&8Buy for $100?"
      - "pay:100"
      - "give-item:DIAMOND_SWORD"
```

> **Using `confirm`?** Put `pay` after it, as above. A `pay` in `requirements` is taken before the player confirms. Use `has-money` in `requirements` instead.

### To open a whole menu

Put `requirements` at the top of the file, next to `title`, or use `/sc menu require <menu> <requirements>`. The menu stays shut until they pass. `/sc menu open` skips them, so test with the menu's own command.

### Adding your own

A module can add a requirement with `registerRequirement`. Implement `MenuRequirement` so ticks, crosses and locked items work too:

```java
registerRequirement("mine-level", new MenuRequirement() {
    @Override
    public boolean check(Player player, String value) {
        return mines.getLevel(player) >= Integer.parseInt(value);
    }

    @Override
    public String describe(Player player, String value) {
        return "Mine level " + value;
    }

    @Override
    public void deny(Player player, String value) {
        player.sendMessage("You need mine level " + value + ".");
    }
});
```

Server owners can then use `mine-level:10`.

## Confirm screens

Put `confirm` before anything that shouldn't happen by accident:

```yaml
  reset:
    slot: 22
    material: TNT
    name: "&cReset your plot"
    actions:
      - "confirm:&8Reset your plot?"
      - "command:plot reset"
      - "message:&aYour plot was reset."
```

The player sees a menu with Confirm and Cancel. Everything after `confirm` only runs if they click Confirm. Empty slots are filled with black glass. Clicking Cancel or closing the menu stops it.

## Cooldowns

```yaml
  daily:
    slot: 13
    material: SUNFLOWER
    name: "&eDaily reward"
    cooldown: 86400
    actions:
      - "give-money:100"
```

`cooldown` is in seconds, for each player and each item. `86400` is one day. Players with `shacore.cooldown.bypass` skip it.

> **Note:** Cooldowns reset when the server restarts.

## Placeholders

Titles, names, lore and actions can show information about the player, such as `%player%` or `%balance%`. See [Placeholders](Economy-and-Placeholders#placeholders) for the full list.

```yaml
title: "&8Welcome, %player%"
```

To show the item that was clicked, such as "You bought Diamond Sword for $100", use [`%item_name%` and `%item_price%`](Economy-and-Placeholders#the-clicked-item) in its actions.

## Full example

A small shop with a balance display, a confirm screen and a VIP-only item:

```yaml
title: "&8Shop"
type: chest
rows: 3
items:
  balance:
    slot: 4
    material: GOLD_INGOT
    name: "&eYour balance"
    lore:
      - "&f%balance%"
  sword:
    slot: 11
    material: DIAMOND_SWORD
    name: "&bDiamond Sword"
    lore:
      - "&7Price: &f$100"
    actions:
      - "confirm:&8Buy for $100?"
      - "pay:100"
      - "give-item:DIAMOND_SWORD"
      - "message:&aBought a diamond sword!"
  elytra:
    slot: 15
    material: ELYTRA
    name: "&dElytra"
    lore:
      - "&7Price: &f$5,000"
    permission: "vip.shop"
    actions:
      - "confirm:&8Buy for $5,000?"
      - "pay:5000"
      - "give-item:ELYTRA"
  close:
    slot: 22
    material: BARRIER
    name: "&cClose"
    actions:
      - "close"
```
