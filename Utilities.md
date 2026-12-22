# Utilities

Small tools ShaCore includes for plugins and modules.

## ItemBuilder

Builds an item in one chain:

```java
ItemStack sword = new ItemBuilder(Material.DIAMOND_SWORD)
        .name("&bLegendary Sword")
        .lore("&7A very sharp blade", "&#ff7a1aRare")
        .enchant(Enchantment.SHARPNESS, 5)
        .glow()
        .build();
```

You can also start from an existing item: `new ItemBuilder(itemStack)`. Names and lore are coloured for you.

## ColorUtil

Turns `&` codes and `&#RRGGBB` hex codes into colours:

```java
String text = ColorUtil.color("&aGreen and &#ff7a1aorange");
```

## Placeholders

Fills in placeholders such as `%player%` for a player, including PlaceholderAPI ones when it's installed:

```java
String text = Placeholders.apply(player, "&aWelcome, %player%! You have %balance%.");
```

Add your own:

```java
Placeholders.register("rank", player -> getRank(player));
```

From a module, use `registerPlaceholder(...)` instead, so it's removed when the module stops.

## Cooldowns

Tracks cooldowns for any key, such as a player's UUID:

```java
private final Cooldowns<UUID> kitCooldowns = new Cooldowns<>();

if (!kitCooldowns.tryStart(player.getUniqueId(), Duration.ofHours(1))) {
    player.sendMessage("Wait " + kitCooldowns.remainingSeconds(player.getUniqueId()) + "s");
    return;
}
giveKit(player);
```

| Method | Does |
|---|---|
| `tryStart(key, duration)` | Starts the cooldown and returns `true`, or returns `false` if one is already running |
| `start(key, duration)` | Starts or restarts the cooldown |
| `isActive(key)` | `true` while it's running |
| `remainingMillis(key)`, `remainingSeconds(key)` | Time left |
| `clear(key)`, `clearAll()` | Removes cooldowns |

> Cooldowns are kept in memory, so they reset when the server restarts. For cooldowns that last through a restart, such as a daily kit, save the time in [player data](Player-Data).
