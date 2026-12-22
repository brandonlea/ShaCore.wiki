# Kits

Kits give players a set of items, such as starter gear or a daily reward. Build kits in a menu, without touching a config file. Players see every kit in a menu, preview exactly what's inside, and claim it with a click.

**Requires [ShaCore](Installing).**

## Features

- **Build kits in a menu.** Drag items in, or copy your whole inventory, armor included. Set the icon, name, description, cooldown, price and more with buttons.
- **Preview before claiming.** The preview shows the kit laid out like a player's inventory, with armor and the off-hand.
- **Cooldowns that last through restarts**, such as once a day, and one-time kits.
- **Paid kits** with Vault, with a confirm screen before paying.
- **Starter kits** given to new players the first time they join.
- **Permissions for each kit**, with locked kits greyed out or hidden.
- **Console commands** run when a kit is claimed, such as giving money or a rank.
- **Armor goes straight on** if the player's armor slots are empty, and items go back into the same hotbar slots when they're free.
- **Full inventories handled your way:** drop the extra items at the player's feet, or refuse until they make room.
- Every message and all the menu text can be changed in `config.yml`.

## Installing

1. Install [ShaCore](Installing) 1.0.0 or newer.
2. Put `Kits-1.0.0.jar` in `plugins/ShaCore/modules/`. **Not** in `plugins/`.
3. Restart the server.

If another plugin such as EssentialsX also has `/kit`, use `/kits:kit` for this one.

## Making a kit

1. Put the items you want in your inventory, including armor, and run `/createkit warrior`. Or run `/createkit` with no name to type the name in an anvil, or click **Create a kit** in `/kits`.
2. The kit editor opens. The top four rows are the inventory, with the hotbar on the fourth row. The fifth row holds the helmet, chestplate, leggings, boots and off-hand.
3. Drag items in or out to change the kit.
4. Use the buttons along the bottom:

| Button | Left-click | Right-click |
|---|---|---|
| Icon | Click with an item to use it as the icon | Reset |
| Display name | Type a new name in chat | Reset |
| Cooldown | Type a time, such as `30m`, `12h`, `1d` or `1d12h` | Remove |
| Price | Type a price | Make it free |
| One time only | Turn on or off | |
| Needs a permission | Turn on or off | |
| Starter kit | Turn on or off | |
| Description | Add a line | Remove the last line. Shift-right-click clears it |
| Commands | Add a console command, with `%player%` for the player | Remove the last one. Shift-right-click clears them |
| Copy your inventory | Shift-click to replace the kit's items with your inventory | |
| Delete kit | Shift-click, then confirm | |

5. Close the editor, or click **Save and close**, to save it.

Items you drag into the editor are moved out of your inventory, not copied. Build kits in creative mode, or use **Copy your inventory**.

Edit a kit later with `/editkit <name>`, or shift-right-click it in `/kits`.

## How players use it

- `/kits` or `/kit` opens the menu. Kits ready to claim glow.
- **Left-click** a kit to claim it. Paid kits ask to confirm first.
- **Right-click** a kit to preview it.
- `/kit <name>` claims a kit straight away.

## Commands

| Command | Description | Permission |
|---|---|---|
| `/kit [name]` | Claims a kit, or opens the menu with no name | `kits.use` |
| `/kits` | Opens the menu | `kits.use` |
| `/createkit [name]` | Creates a kit from your inventory and opens the editor. With no name, asks for one in an anvil | `kits.admin` |
| `/editkit <name>` | Opens the editor | `kits.admin` |
| `/delkit <name>` | Deletes a kit | `kits.admin` |
| `/givekit <player> <kit>` | Gives a kit, ignoring cooldowns, prices and permissions | `kits.admin` |
| `/resetkit <player> [kit]` | Resets a player's cooldown or one-time claim for one kit, or every kit | `kits.admin` |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `kits.use` | Everyone | Claim kits and open the menu |
| `kits.admin` | Operators | Create, edit, delete, give and reset kits |
| `kits.kit.<name>` | Operators | Claim a kit that has **Needs a permission** turned on |
| `kits.bypass.cooldown` | Operators | Skip cooldowns. One-time kits still only work once |
| `kits.bypass.price` | Operators | Claim paid kits for free |

## Config

`plugins/ShaCore/modules/Kits/config.yml`:

| Setting | Default | Meaning |
|---|---|---|
| `kits.full-inventory` | `drop` | `drop` puts items that don't fit at the player's feet. `refuse` stops the claim until they make room |
| `kits.hide-locked` | `false` | Hides kits a player can't claim because of a permission, instead of greying them out |
| `kits.claim-sound` | `entity.player.levelup` | The sound played when claiming. Leave empty for none |
| `menu.title`, `menu.rows` | `&8Kits`, `4` | The menu's title and size, from 2 to 6 rows |
| `menu.default-icon` | `CHEST` | The icon for kits without their own |
| `menu.lore` | | The status lines under each kit, such as `available` and `cooldown` |

All messages are under `messages:`. Kits are saved in `kits.yml` in the same folder. Each player's claims are saved in their ShaCore player file, so cooldowns last through restarts.

## Placeholder

| Placeholder | Value |
|---|---|
| `%kits_available%` | How many kits the player can claim right now |

## Where kits are saved

Kits are saved in `plugins/ShaCore/modules/Kits/kits.yml`. Back it up with the rest of the ShaCore folder.

## Links

- [Source code](https://github.com/brandonlea/KitModule)
- [Report a bug](https://github.com/brandonlea/KitModule/issues)
