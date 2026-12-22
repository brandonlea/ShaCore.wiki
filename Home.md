# Welcome to ShaCore

ShaCore is a free core plugin for Spigot and Paper servers. It lets you **build menus in game** without touching a config file, **edit items** with a menu, and **add features with modules**, so your server only runs what it needs.

This wiki explains everything step by step. You don't need to know how to code, unless you want to write your own modules.

## Where to start

| I want to... | Go to |
|---|---|
| Install ShaCore | [Installing](Installing) |
| Make my first menu | [Your First Menu](Your-First-Menu) |
| See every command | [Commands and Permissions](Commands-and-Permissions) |
| Learn the menu editor properly | [Menu Editor](Menu-Editor) |
| Write menus in a file | [Menus in YAML](Menus-in-YAML) |
| Make custom items | [Item Editor](Item-Editor) |
| Make a shop | [Economy and Placeholders](Economy-and-Placeholders) |
| Change ShaCore's messages | [Configs and Messages](Configs-and-Messages) |
| Fix a problem | [FAQ](FAQ) |

## Free modules

Modules add features to ShaCore. Each one is a small jar you drop into `plugins/ShaCore/modules/`.

| Module | What it adds |
|---|---|
| [Warps](Warps) | Server warps with a menu, custom icons and permissions |
| [Homes](Homes) | Player homes with a menu and limits for each rank |
| [Kits](Kits) | Kits built in a menu, with previews, cooldowns, prices and starter kits |

## For developers

ShaCore handles commands, configs, menus, player data and scheduling, so a module only contains the code for its own feature. Start with [Writing a Module](Writing-a-Module).

## Requirements

| | Version |
|---|---|
| Server | Spigot 1.21.11, or a fork such as Paper |
| Java | 21 or newer |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin | Optional, for money in menus |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Optional, for more placeholders |

## Links

- [Download ShaCore](https://github.com/brandonlea/ShaCore/releases/latest)
- [Source code](https://github.com/brandonlea/ShaCore)
- [Report a bug](https://github.com/brandonlea/ShaCore/issues)
