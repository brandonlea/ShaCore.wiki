# Player Data

ShaCore saves a file for every player. Modules store their data in it, such as each player's homes.

## For server owners

### Where it's saved

`plugins/ShaCore/players/<uuid>.yml`

Each file is named after the player's **UUID**, not their name, so it keeps working if they change their name. Find a player's UUID on a site such as namemc.com, or with `/sc player <name>`.

### What's in a file

```yaml
name: Steve
first-join: 1766000000000
last-join: 1766089000000
modules:
  Homes:
    homes:
      base:
        world: world
        x: 100.5
        y: 64.0
        z: -20.5
```

- `name` is their name when they last joined.
- `first-join` and `last-join` are times, stored as numbers. Use `%first_join%` and `%last_join%` to show them as dates.
- `modules` holds each module's data, separately, so modules can't overwrite each other.

### When it's saved

- Loaded when the player joins.
- Saved when they leave.
- Everyone online is saved **every 5 minutes**, and when the server stops.

### Looking someone up

```
/sc player Steve
```

This shows when they first and last joined, whether they're online, and which modules have saved data for them. It works for offline players too.

### Editing a file

Only edit a player's file while **they're offline**. If they're online, ShaCore overwrites your change when it next saves.

### Resetting a player

Stop the server and delete their file. They'll be treated as a new player next time they join, which also counts as their first join again.

## For developers

### Your module's data

`getPlayerData(player)` gives your module its own section of the player's file, under `modules.<your module name>`:

```java
getPlayerData(player).set("kits.starter.claimed", true);
boolean claimed = getPlayerData(player).getBoolean("kits.starter.claimed", false);
```

- It's a normal Bukkit `ConfigurationSection`, so `getInt`, `getString`, `getStringList` and the rest all work.
- **ShaCore saves it for you.** Just change it.
- Call it on the main thread, for online players.

### Offline players

Load their file in the background:

```java
getPlayerDataManager().load(uuid).thenAccept(data -> {
    if (data == null) {
        return;
    }
    data.section("modules." + getName()).set("kits.starter.claimed", false);
    getPlayerDataManager().save(data);
});
```

- `data` is `null` if the player has never joined.
- **Offline data isn't saved for you.** Call `save(data)` after changing it.

### First join

`PlayerFirstJoinEvent` fires the first time a player joins:

```java
public final class StarterKitListener implements Listener {

    @EventHandler
    public void onFirstJoin(PlayerFirstJoinEvent event) {
        event.getPlayer().getInventory().addItem(new ItemStack(Material.STONE_SWORD));
    }
}
```

Register it with `registerListener(new StarterKitListener())` in `onStart()`.

### Tips

- **Keep keys simple.** Avoid `.` in your own keys, because YAML uses it to split sections. Homes only allows letters, numbers, `-` and `_` in home names for this reason.
- **Store small things.** Player files are loaded for everyone online, so put large shared data, such as a list of every kit, in your own config instead.
