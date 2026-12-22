# Item Editor

The item editor changes the item in your hand: its name, lore, enchantments and more. It's the quickest way to make items for menus, rewards and events.

## Opening it

1. Hold the item in your main hand.
2. Run `/sc item`.

A menu opens with your item at the top. **Changes apply to the item in your hand straight away**, so you can see them in the preview.

## The buttons

| Button | Left-click | Right-click |
|---|---|---|
| **Name** | Type a new name in chat | Reset to the normal name |
| **Lore** | Type a new line in chat | Remove the last line. Shift-right-click removes all lines |
| **Enchantments** | Open the enchantment list | |
| **Amount** | Add 1. Shift-left-click for a full stack | Remove 1. Shift-right-click to go back to 1 |
| **Glow** | Turn the enchanted shine on or off | |
| **Unbreakable** | Turn unbreakable on or off | |
| **Hide details** | Hide or show the item's extra details, such as enchantments and attributes | |
| **Give a copy** | Put a copy in your inventory | |

When chat asks you to type, use `&` colour codes, or type `cancel` to go back.

## Enchantments

In the enchantment list:

| Click | Does |
|---|---|
| Left-click | Adds a level |
| Right-click | Removes a level |
| Shift-left-click | Sets the normal maximum level |
| Shift-right-click | Removes the enchantment |

- Levels go up to **255**.
- **Any enchantment can go on any item.** Greyed-out ones are enchantments the item couldn't normally have, but you can still add them.

## Commands

If you already know what you want, commands are quicker:

```
/sc item name &bLegendary Sword
/sc item lore add &7Forged in the nether
/sc item lore set 1 &7Forged in the end
/sc item lore remove 2
/sc item lore clear
/sc item enchant sharpness 10
/sc item enchant sharpness 0
/sc item glow
/sc item unbreakable
```

- `/sc item name none` resets the name.
- Lore line `1` is the top line.
- Enchantment level `0` removes the enchantment.

## Colours

| Code | Colour | Code | Colour |
|---|---|---|---|
| `&0` | Black | `&8` | Dark grey |
| `&1` | Dark blue | `&9` | Blue |
| `&2` | Dark green | `&a` | Green |
| `&3` | Dark aqua | `&b` | Aqua |
| `&4` | Dark red | `&c` | Red |
| `&5` | Purple | `&d` | Pink |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Grey | `&f` | White |

| Code | Style |
|---|---|
| `&l` | **Bold** |
| `&o` | *Italic* |
| `&n` | Underline |
| `&m` | Strikethrough |
| `&k` | Scrambled |
| `&r` | Reset |

**Hex colours** work too: `&#ff7a1a` for orange, for example. Any colour picker shows you the hex code.

## Making an item for a menu

1. Hold any item and run `/sc item`.
2. Give it a name and lore, and add the glow.
3. Click **Give a copy** to keep a spare.
4. Open your menu with `/sc menu edit <name>` and drag it in.

## Permission

All of the item editor needs `shacore.admin` and `shacore.admin.item`. See [Commands and Permissions](Commands-and-Permissions).
