# Configs and Messages

## messages.yml

Every message ShaCore sends is in `plugins/ShaCore/messages.yml`. Change any of them, then run `/sc reload`.

### The prefix

`prefix` is added to the start of ShaCore's messages:

```yaml
prefix: "&8[&a&lShaCore&8] &7"
```

To use your server's name:

```yaml
prefix: "&8[&b&lMyServer&8] &7"
```

Set it to `""` for no prefix.

### Words in curly brackets

Some messages have words in `{curly brackets}`, such as `{player}` or `{time}`. ShaCore fills these in. You can move them around or remove them, but don't rename them.

```yaml
cooldown: "&cPlease wait &e{time}s &cbefore using this again."
```

### Colours

Use `&` codes such as `&a` for green, or hex colours such as `&#ff7a1a`. The full list is on the [Item Editor](Item-Editor#colours) page.

### Useful messages to change

| Key | Shown when |
|---|---|
| `prefix` | Added to the start of messages |
| `no-permission` | A player uses a command they can't use |
| `cooldown` | A player has to wait before using something again |
| `menu-locked` | A player clicks a locked menu item |
| `menu-locked-item` | The name of the grey locked pane |
| `menu-confirm-title` | The title of "Are you sure?" menus |
| `not-enough-money` | A player can't afford something |
| `economy-disabled` | Vault or an economy plugin is missing |
| `date-format` | How `%first_join%` and `%last_join%` look |

If you delete a message by accident, just run `/sc reload`. ShaCore adds any missing message back with its default text. To reset every message, delete `messages.yml` and run `/sc reload`.

## Module configs

Each module has its own folder in `plugins/ShaCore/modules/`, such as `modules/Warps/config.yml`. Module messages are in their own config, not in ShaCore's `messages.yml`.

After changing a module's config, run `/sc reload`.

See each module's page for its settings:
- [Warps config](Warps#config)
- [Homes config](Homes#config)

## Menu files

Menus are saved in `plugins/ShaCore/menus/`, one file for each menu. See [Menus in YAML](Menus-in-YAML).

## Player files

Each player has a file in `plugins/ShaCore/players/`, named after their UUID. See [Player Data](Player-Data).

## Backing up

To back up everything ShaCore and its modules store, copy the whole `plugins/ShaCore/` folder. Do it while the server is stopped, so every file is fully saved.
