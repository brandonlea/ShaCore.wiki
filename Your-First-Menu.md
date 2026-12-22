# Your First Menu

In this guide you'll build a small server menu with three buttons, all in game. It takes about five minutes.

You need to be a server operator, or have the [menu permissions](Commands-and-Permissions).

## What you'll make

A 3-row menu with:
- a **compass** that sends a welcome message
- an **ender pearl** that opens the warp menu (if you have the [Warps](Warps) module)
- a **barrier** that closes the menu

## 1. Get ready

Switch to creative mode:

```
/gamemode creative
```

This matters because the editor **takes items out of your inventory** when you place them, it doesn't copy them. In creative mode you can middle-click items to get as many copies as you want.

Put a compass, an ender pearl and a barrier in your hotbar.

## 2. Create the menu

```
/sc menu create main chest 3
```

- `main` is the menu's name. Use lowercase letters, numbers, `-` and `_`.
- `chest` is the type of menu.
- `3` is the number of rows, from 1 to 6.

An empty chest menu opens. This is the **editor**.

## 3. Place the items

Drag the compass, the ender pearl and the barrier into the menu, wherever you like. A good layout for 3 rows is slots in the middle row.

> **Tip:** Want nicer names and lore first? Hold the item, run `/sc item`, and edit it before placing it. See the [Item Editor](Item-Editor).

## 4. Set what each item does

**Shift-right-click** the compass. The menu closes and chat asks you what it should do. Type:

```
message:&aWelcome to the server!
```

The editor opens again.

**Shift-right-click** the ender pearl and type:

```
close; command:warps
```

The `;` separates two actions. This one closes the menu, then runs `/warps` as the player.

**Shift-right-click** the barrier and type:

```
close
```

## 5. Save it

Close the menu with **Esc**. ShaCore saves it to `plugins/ShaCore/menus/main.yml`.

## 6. Try it

```
/sc menu open main
```

Click each item to check it works.

## 7. Let players open it

Players can't use `/sc menu open` themselves, so give the menu its own command:

```
/sc menu command main menu
```

Every player can now open it with `/menu`. To only let some players open it, add a permission to `plugins/ShaCore/menus/main.yml`, then run `/sc reload`:

```yaml
permission: server.menu
```

See [Opening a menu with a command](Menus-in-YAML#opening-a-menu-with-a-command) for aliases and more.

You can still open it for a player from the console, or from an NPC plugin:

```
sc menu open main <player>
```

## Changing it later

| To... | Run |
|---|---|
| Move, add or remove items | `/sc menu edit main` |
| Change the title | `/sc menu title main &8Server Menu` |
| Change or remove its command | `/sc menu command main <command\|none>` |
| Delete it | `/sc menu delete main` |
| See all your menus | `/sc menu list` |

## What next?

- Make items only work for certain ranks: see [Menu Editor](Menu-Editor#permissions).
- Different actions for left and right click: see [Menu Editor](Menu-Editor#click-types).
- Make a shop: see [Economy and Placeholders](Economy-and-Placeholders).
- Show the player's name in the menu: see [placeholders](Economy-and-Placeholders#placeholders).
