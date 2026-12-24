# Changelog

What changed in each version of ShaCore and its modules. The newest versions are at the top.

## ShaCore

### 1.3.2

- **Item placeholders:** use `%item_name%`, `%item_amount%` and `%item_price%` in a menu item's actions to show what was clicked and what it cost. See [Placeholders](Economy-and-Placeholders#the-clicked-item)
- **Redefine regions:** move or resize a region with `/sc region redefine <name>` or the new button in the region editor. Its actions, cooldown and colour are kept. See [Regions](Regions#move-or-resize-a-region)

### 1.3.1

- **Fixed the enchantment list on Paper:** the item editor's Enchantments button caused an error, as did opening the editor with an enchanted item

### 1.3.0

- **Regions:** mark out areas with a wand, see their outline in game, and run actions when players walk in or out. Make portals, shop areas and welcome messages without any code. See [Regions](Regions)
- **Region editor:** `/sc region edit` sets a region's actions, cooldown and outline in a menu
- **Item requirements:** lock menu items until a player has a rank, level, money, items or any placeholder value, with ticks and crosses in the lore. Press **Q** on an item in the menu editor. See [requirements](Menus-in-YAML#requirements)
- **Menu requirements:** stop a menu opening until requirements pass, with `/sc menu require`
- **New actions:** `title:`, `actionbar:`, `sound:`, `give-item:`, `sell:` and `console:`, in menus and regions
- **Confirm menus** are filled with black glass
- **Cleaner console:** a coloured startup summary, a clear warning when a module fails, and help when another plugin such as EssentialsX takes a command
- **For developers:** `ShaCore.get()`, `getRegions()`, region events, and `registerRequirement()` in modules

### 1.2.0

- **messages.yml has comments:** messages are grouped by what they're for, with a note on each group. The message names haven't changed, so your edited messages are kept
- **New messages appear automatically:** messages added in updates are added to your file, without changing the ones you've edited
- **config.yml:** set how often player data is saved, and turn modules off without deleting them
- **For developers:** events for menus opening, closing, clicks and actions, for modules starting and stopping, and for `/sc reload`. See [Events](Events)
- **For developers:** `useDefaultsFromJar()` adds new settings to existing config files, and `MessageFile` handles module messages and their prefix

### 1.1.0

- **Menu commands:** give a menu its own command, such as `/shop`, with `command:` and `aliases:` in its file or `/sc menu command <name> <command|none>`. Players no longer need another plugin to open menus
- **Menu permissions:** `permission:` in a menu's file stops players without it from opening the menu

### 1.0.0

The first release.

- **Menu editor:** build menus in game by dragging items in, and set actions and permissions by shift-clicking
- **Menu types:** chest, hopper, furnace, brewing, anvil text input and more
- **Menu actions:** close, run commands, open menus, send messages, give and take money, and confirm screens
- **Menu items:** several actions, different actions for each click type, permissions, locked items and cooldowns
- **Requirements:** check permissions and money, and charge players
- **Item editor:** change names, lore, enchantments, amount, glow and unbreakable, in a menu or with commands
- **Economy:** Vault support
- **Placeholders:** built-in placeholders and PlaceholderAPI support
- **Player data:** a file for every player, with first and last join times
- **Modules:** load features from `plugins/ShaCore/modules/`, with a version check
- **For developers:** commands, configs, menus, paginated menus, player data and scheduling for modules

## Warps

### 1.0.1

- **Fixed:** only operators could use `/warp` and `/warps`. Every player can now use them by default.

### 1.0.0

The first release.

- `/warp`, `/warps`, `/setwarp`, `/delwarp` and `/setwarpicon`
- A warp menu with pages and custom icons
- Optional permissions for each warp
- A teleport countdown that cancels on moving or taking damage

## Homes

### 1.0.0

The first release.

- `/home`, `/homes`, `/sethome`, `/delhome` and `/sethomeicon`
- A homes menu with a confirm screen for deleting
- Home limits for each rank
- A teleport countdown that cancels on moving or taking damage
- Worlds where homes can't be set

## Kits

### 1.0.0

The first release.

- A kit editor menu: drag items in or copy your inventory, and set everything with buttons
- A kits menu, and a preview laid out like the player's inventory
- Cooldowns that last through restarts, and one-time kits
- Paid kits with a confirm screen
- Starter kits for new players
- Permissions for each kit, and console commands when a kit is claimed
