# FAQ

## Installing

### My module doesn't load

Work through these in order:

1. **Is it in the right folder?** Modules go in `plugins/ShaCore/modules/`, not `plugins/`.
2. **Did you restart?** Modules load when the server starts.
3. **Run `/sc modules`.** Is it listed?
4. **Check the console** when the server starts. It says why a module didn't load. If it says ShaCore is too old, [update ShaCore](Installing#updating).

### The console says "Invalid plugin.yml"

You've put a module in `plugins/` instead of `plugins/ShaCore/modules/`. Move it and restart.

### ShaCore doesn't start

The most common cause is an old Java version. ShaCore needs **Java 21 or newer**. Check the console, or ask your host to switch Java.

### Does it work on Paper?

ShaCore is built for Spigot 1.21.11. Paper and other forks of Spigot can run Spigot plugins. If something doesn't work on your fork, [report it](https://github.com/brandonlea/ShaCore/issues).

### Can I use it with EssentialsX?

Yes. If both have a command with the same name, such as `/warp` or `/home`, put the module's name in front to use the module's version: `/warps:warp` or `/homes:home`.

## Menus

### Items disappear from my inventory in the editor

That's how the editor works: placing an item **moves** it into the menu. Build menus in creative mode, where you can middle-click items to copy them. Items you take back out of the editor return to your inventory.

### How do players open my menu?

Give the menu its own command. Run `/sc menu command <menu> <command>`, such as `/sc menu command shop shop`, or add `command: shop` to the menu's file. Players can then open it with `/shop`.

Add `permission: <permission>` to the file to only let some players open it. See [Opening a menu with a command](Menus-in-YAML#opening-a-menu-with-a-command).

`/sc menu open` is an admin command, but you can still use it from the console, or from an NPC plugin, to open a menu for a player:

```
sc menu open <menu> <player>
```

### My menu command opens another plugin's menu

Another plugin already uses that command. ShaCore warns in the console, and the menu opens with `/shacore:<command>` instead. Pick a different command with `/sc menu command`.

### A `command:` action says I don't have permission

`command:` runs the command **as the player who clicked**, so they need permission to use it. Use commands that are safe for players, or give them the permission.

### My menu file won't load

It's usually the YAML formatting:
- Use **spaces, not tabs**.
- Line the indents up exactly.
- Put text with `&`, `%` or `:` in quotes.

Paste the file into a YAML checker to find the line. Then run `/sc reload` and check the console for errors.

### A placeholder shows as text, like `%balance%`

- `%balance%` needs Vault and an economy plugin. Run `/sc debug` to check the economy is hooked.
- PlaceholderAPI placeholders need PlaceholderAPI and the right expansion: `/papi ecloud download <name>`, then `/papi reload`.
- Placeholders from modules, such as `%home_count%`, need that module to be loaded.

### Money actions say the economy isn't available

Install **Vault** and an **economy plugin**, such as EssentialsX, then restart. Vault alone isn't enough: it connects ShaCore to an economy plugin, but doesn't store money itself.

## Warps and Homes

### Only operators can use `/warp`

You have Warps 1.0.0. [Update to 1.0.1 or newer](https://github.com/brandonlea/WarpModule/releases/latest), and delete the old jar.

### Players can't set more homes

Check their limit. Players without a `homes.limit.<number>` permission get `default-limit` from the Homes config, which is 1. See [home limits](Homes#home-limits).

Operators have no limit, so test limits on a normal account, or after running `/deop <name>`.

### The teleport keeps getting cancelled

It cancels if the player walks to another block or takes damage during the countdown. Turning to look around doesn't cancel it. To change this, set `cancel-on-move` or `cancel-on-damage` to `false` in the module's config.

## Getting help

When you ask for help, include:

1. The output of **`/sc debug`**.
2. Any **errors from the console**, especially when the server starts.
3. What you did, what you expected, and what happened.

Ask in the [issues](https://github.com/brandonlea/ShaCore/issues) page.
