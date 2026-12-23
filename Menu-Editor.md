# Menu Editor

The menu editor lets you build menus by dragging items around in game. Each menu is saved to its own file in `plugins/ShaCore/menus/`.

New to it? Follow [Your First Menu](Your-First-Menu) first.

## The basics

| To... | Do this |
|---|---|
| Create a menu | `/sc menu create <name> <type> [rows]` |
| Edit a menu | `/sc menu edit <name>` |
| Add an item | Drag it in from your inventory |
| Remove an item | Drag it back out |
| Set what an item does | **Shift-right-click** it |
| Make an item need a permission | **Shift-left-click** it |
| Make an item need money, a level, items or a rank | Press **Q** on it. See [requirements](Menus-in-YAML#requirements) |
| Choose what happens when they don't have it | Press **Ctrl+Q** on it |
| Save | Close the menu |
| Let players open it with a command | `/sc menu command <name> <command>` |

> **Important:** Items you place are **moved** out of your inventory, not copied. Build in creative mode, where you can middle-click items to copy them.

## Menu types

Choose the type when you create the menu.

| Type | Size |
|---|---|
| `chest` | 1 to 6 rows. Set the rows at the end, such as `/sc menu create shop chest 6` |
| `ender_chest`, `barrel`, `shulker_box` | 3 rows |
| `hopper` | 5 slots in a row |
| `dispenser`, `dropper` | 3 by 3 |
| `furnace`, `blast_furnace`, `smoker` | 3 slots |
| `brewing` | 5 slots |
| `anvil` | A text box the player types in. See [Anvil menus](#anvil-menus) |

Menu names can use lowercase letters, numbers, `-` and `_`, up to 32 characters.

## Actions

When you shift-right-click an item, the menu closes and chat asks what the item should do. Type an action and press Enter. The editor then opens again.

| Action | What it does | Example |
|---|---|---|
| `close` | Closes the menu | `close` |
| `command:<command>` | Runs a command as the player, without the `/` | `command:spawn` |
| `open:<menu>` | Opens another menu | `open:shop` |
| `message:<text>` | Sends the player a message. Colour codes work | `message:&aHello!` |
| `give-money:<amount>` | Gives the player money. Needs Vault | `give-money:100` |
| `take-money:<amount>` | Takes money, even if they can't afford it. Needs Vault | `take-money:50` |
| `confirm` or `confirm:<title>` | Asks "Are you sure?" first. Everything after it waits for the player to click Confirm | `confirm:&8Buy this?` |

There are also checks that stop the actions if they fail, such as `pay:100`. See [Requirements](Menus-in-YAML#requirements).

### Several actions on one item

Separate them with `;`. They run in order, left to right:

```
close; command:spawn; message:&aWelcome to spawn!
```

### Removing or keeping actions

- Type `none` to remove all of an item's actions.
- Type `cancel` to go back without changing anything.

> **Note:** `command:` runs the command **as the player**, so they need permission to use it. To give items or ranks, use a plugin command the player is allowed to run, or see the shop example in [Economy and Placeholders](Economy-and-Placeholders).

## Click types

An item can do different things for different clicks. Put the click type in square brackets before the action:

```
[left] command:shop buy sword 1; [shift-left] command:shop buy sword 64; [right] open:sword-info
```

| Click type | Means |
|---|---|
| `[left]` | Left-click |
| `[right]` | Right-click |
| `[shift-left]` | Shift and left-click |
| `[shift-right]` | Shift and right-click |

Actions without a click type run for every click that doesn't have its own. For example:

```
[left] command:shop buy sword; message:&7Left-click to buy!
```

Here, a left-click buys the sword, and any other click shows the message.

## Permissions

Shift-left-click an item and type a permission, such as:

```
vip.kit
```

Players without that permission see a grey **Locked** pane in that slot instead, and can't use it.

- Type `none` to remove the permission.
- To show your own locked item, or hide the item completely, edit the menu file. See [Menus in YAML](Menus-in-YAML#permissions).

The permission can be anything you like. Give it to a rank with your permissions plugin.

## Changing a menu's title

```
/sc menu title <name> <title>
```

For example:

```
/sc menu title shop &8&lServer Shop
```

Colour codes and [placeholders](Economy-and-Placeholders#placeholders) work, so `&8Hi, %player%` shows each player's name.

## Letting players open a menu

`/sc menu open` is only for admins. Give the menu its own command so players can open it:

```
/sc menu command shop shop
```

Players can now type `/shop`. Use `none` to remove the command again:

```
/sc menu command shop none
```

To make the menu need a permission, or to add aliases such as `/store`, add `permission:` and `aliases:` to the menu's file. See [Menus in YAML](Menus-in-YAML#opening-a-menu-with-a-command). The editor keeps these settings when you save the menu.

## Anvil menus

An anvil menu asks the player to type something, such as a name. The player types in the rename box and clicks the result slot to submit. Closing the anvil cancels it.

### Building one

1. Run `/sc menu create <name> anvil`. The editor opens as a real anvil.
2. Put an item in the **left** slot. This is the item the player "renames", so it sets the look of the text box. A paper or name tag works well.
3. Put an item in the **right** slot if you want a decoration. This is optional.
4. Click the **result** slot while holding an item, to make it the submit button. Click it with an empty hand to go back to the default paper.
5. Type in the rename box to set the starting text, or clear it to start empty.
6. Shift-right-click any slot to set what happens when the player submits.
7. Close the anvil to save it.

### Using what the player typed

`{input}` is replaced with the text the player typed. Use it in the submit actions:

```
command:warp {input}; message:&aGoing to {input}!
```

You can also use `{input}` in the result button's name and lore, so it updates as they type. If the button has no name, it shows the typed text.

## Tips

- **Make nice items first** with the [Item Editor](Item-Editor), then drag them in.
- **Fill empty slots** with grey glass panes to make the menu look finished. Panes with no actions do nothing when clicked.
- **Menus stay safe:** players can't take items out of a menu or put items in.
- **Need more control?** Every menu is a file you can edit by hand. See [Menus in YAML](Menus-in-YAML).
