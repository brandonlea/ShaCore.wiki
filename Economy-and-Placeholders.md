# Economy and Placeholders

## Economy

With [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin installed, menus can charge players, pay them and show their balance. This lets you make shops, rewards and paid perks.

### Setting it up

1. Install **Vault**.
2. Install an **economy plugin**, such as EssentialsX.
3. Restart the server.

ShaCore finds them automatically once the server has started. Run `/sc debug` to check: it shows whether the economy is hooked.

Without Vault, everything else in ShaCore still works. Money actions just tell the player the economy isn't available.

### Money actions and requirements

| Use | What it does |
|---|---|
| `pay:<amount>` | **Charges the player.** If they can't afford it, they get a message and the rest of the actions don't run |
| `has-money:<amount>` | Checks they have enough, **without** taking it |
| `give-money:<amount>` | Gives them money |
| `take-money:<amount>` | Takes money **without checking** they have enough |

For shops, use `pay`. It checks and charges in one step.

### Making a shop item

1. Run `/sc menu edit shop` (or create it first).
2. Place the item you're selling.
3. Shift-right-click it and type:

```
confirm:&8Buy for $100?; pay:100; command:shop give sword; message:&aBought!
```

When a player clicks it:
1. They're asked to confirm.
2. If they confirm, $100 is taken. If they can't afford it, they're told and nothing else happens.
3. The command gives them the item.
4. They get a message.

> **Giving items:** `command:` runs as the player, so the player needs permission to use that command. Use a command from a plugin that's safe for players to run, or a kits plugin.

### Showing prices and balances

Add the price to the item's lore, and show the balance with `%balance%`:

```yaml
    lore:
      - "&7Price: &f$100"
      - "&7Your balance: &f%balance%"
```

### Messages

The money messages are in `messages.yml`:

| Key | Shown when |
|---|---|
| `not-enough-money` | The player can't afford something. Can use `{price}` and `{balance}` |
| `economy-disabled` | Vault or an economy plugin isn't installed |

## Placeholders

Placeholders are replaced with information about the player who opens the menu. They work in **menu titles, item names, lore and actions**.

### Built in

| Placeholder | Shows |
|---|---|
| `%player%` | The player's name |
| `%player_displayname%` | Their display name, including nicknames |
| `%uuid%` | Their UUID |
| `%world%` | The world they're in |
| `%online%` | How many players are online |
| `%max_players%` | The server's player limit |
| `%first_join%` | When they first joined |
| `%last_join%` | When they last joined |
| `%balance%` | Their money, formatted by your economy plugin. Needs Vault |

### The clicked item

Use these in a menu item's actions, so you can copy the same message onto every item. They need ShaCore 1.3.2.

| Placeholder | Shows |
|---|---|
| `%item_name%` | The item's name, or its type (such as `Diamond Sword`) if it has no custom name |
| `%item_amount%` | How many are in the stack |
| `%item_price%` | What the item's `pay:` costs, such as `$100`. Several are added together |

```yaml
    actions:
      - "confirm:&8Buy %item_name%&8?"
      - "pay:100"
      - "give-item:DIAMOND_SWORD"
      - "message:&aYou bought %item_name% &afor %item_price%!"
```

They work in the item's actions and `deny`, but not in names, lore, regions or anvil menus. The name keeps its own colours, so add a colour code after it.

### From modules

| Placeholder | Module | Shows |
|---|---|---|
| `%warp_count%` | [Warps](Warps) | How many warps the player can use |
| `%home_count%` | [Homes](Homes) | How many homes the player has |
| `%home_limit%` | [Homes](Homes) | How many homes they're allowed |
| `%kits_available%` | [Kits](Kits) | How many kits the player can claim right now |

### PlaceholderAPI

If [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed, **every PlaceholderAPI placeholder works in ShaCore menus too**, such as `%vault_eco_balance%` or placeholders from your ranks plugin. Install the expansions you need with `/papi ecloud download <name>`.

### Example

```yaml
title: "&8Welcome, %player%"
items:
  profile:
    slot: 4
    material: PLAYER_HEAD
    name: "&a%player%"
    lore:
      - "&7First joined: &f%first_join%"
      - "&7Balance: &f%balance%"
      - "&7Online: &f%online%/%max_players%"
```

### Using placeholders in actions

```
message:&aHi %player%, you have %balance%!
```

### Date format

`%first_join%` and `%last_join%` use `date-format` in `messages.yml`. The default is `dd/MM/yyyy`, such as `18/12/2026`.

| Format | Shows |
|---|---|
| `dd/MM/yyyy` | 18/12/2026 |
| `MM/dd/yyyy` | 12/18/2026 |
| `yyyy-MM-dd` | 2026-12-18 |
| `dd MMM yyyy` | 18 Dec 2026 |
| `dd/MM/yyyy HH:mm` | 18/12/2026 14:30 |
