# Writing a Module

A module is a small jar that ShaCore loads from `plugins/ShaCore/modules/`. ShaCore gives it commands, configs, menus, player data and scheduling, so your module only contains the code for its own feature.

You'll need to know some Java and how to build with Maven.

## Why a module instead of a plugin?

| | A normal plugin | A ShaCore module |
|---|---|---|
| Commands | Write a `CommandExecutor`, add it to `plugin.yml`, do your own tab completion | One class, with arguments and tab completion done for you |
| Configs | Save defaults and read values yourself | Extend `Config` and read values into fields |
| Player data | Make your own storage | Call `getPlayerData(player)` |
| Menus | Handle inventory clicks yourself | Extend `Menu` or `PaginatedMenu` |
| Reloading | Unregister listeners and cancel tasks yourself | Done for you |

## Quick start: the template

The fastest way to start is the **[module template](https://github.com/brandonlea/ShaCore-Module-Template)**. It has a working module with a config, a command, a listener and a placeholder.

1. On the template's GitHub page, click **Use this template** to make your own copy.
2. Open it in IntelliJ.
3. Rename the package `dev.example.examplemodule` and the classes to suit your module.
4. Change `name`, `main`, `description` and `author` in `src/main/resources/module.yml`.
5. Build with `mvn package`.
6. Copy the jar from `target/` into `plugins/ShaCore/modules/` and restart.

The rest of this page explains each part, if you'd rather set it up yourself or want to understand the template.

## 1. Add ShaCore to your pom.xml

ShaCore is published through [JitPack](https://jitpack.io/#brandonlea/ShaCore):

```xml
<repositories>
    <repository>
        <id>spigotmc-repo</id>
        <url>https://hub.spigotmc.org/nexus/content/repositories/snapshots/</url>
    </repository>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>org.spigotmc</groupId>
        <artifactId>spigot-api</artifactId>
        <version>1.21.11-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>com.github.brandonlea</groupId>
        <artifactId>ShaCore</artifactId>
        <version>v1.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

- The version is a ShaCore release tag, such as `v1.0.0`.
- **Both must be `provided`.** The server already has these classes. If you bundle them into your jar, ShaCore won't recognise your module.

## 2. Add module.yml

Create `src/main/resources/module.yml`:

```yaml
name: Kits
main: dev.yourname.kits.KitsModule
version: 1.0.0
core-version: 1.0.0
description: Kits with cooldowns and a menu
author: YourName
```

| Key | Needed? | What it is |
|---|---|---|
| `name` | Yes | The module's name. Also used for its folder, `plugins/ShaCore/modules/<name>/`, and its command prefix, such as `/kits:kit` |
| `main` | Yes | The full name of your module class, including its package |
| `version` | No | Your module's version. Shown in `/sc modules` |
| `core-version` | No | The oldest ShaCore version your module works with |
| `description`, `author` | No | Shown to server owners |

**Set `core-version` to the ShaCore version you built against.** If a server has an older ShaCore, it gets a clear message telling the owner to update, instead of a crash.

A module doesn't have a `plugin.yml`.

## 3. Write the module class

```java
public final class KitsModule extends Module {

    private KitsConfig settings;

    @Override
    protected void onStart() {
        settings = registerConfig(new KitsConfig(this));
        registerListener(new StarterKitListener(settings));
        registerCommand(new KitCommand(this));
        registerPlaceholder("kits_claimed", player -> String.valueOf(getClaimed(player)));
        getLogger().info("Kits started");
    }

    @Override
    protected void onStop() {
    }
}
```

- `onStart()` runs when the module loads, and again after `/sc reload`.
- `onStop()` runs when the server stops, and before a reload.
- **Do your setup in `onStart()`, not in the constructor.** ShaCore hasn't given your module its tools yet when the constructor runs.

### What ShaCore cleans up for you

Anything you register through these methods is removed when the module stops or reloads:

| Method | Registers |
|---|---|
| `registerConfig(config)` | A config file. Also reloaded by `/sc reload` |
| `registerListener(listener)` | A Bukkit event listener |
| `registerCommand(command)` | A command. See [Commands in Code](Commands-in-Code) |
| `registerPlaceholder(name, function)` | A placeholder for menus, such as `%kits_claimed%` |
| `runTask`, `runLater`, `runTimer` and the `runAsync` versions | A scheduled task |

### Other useful methods

| Method | Gives you |
|---|---|
| `getName()` | The name from `module.yml` |
| `getLogger()` | A logger for console messages |
| `getDataFolder()` | Your module's folder, `plugins/ShaCore/modules/<name>/` |
| `getResource(path)` | A file from inside your jar |
| `getPlugin()` | The ShaCore plugin, for Bukkit methods that need a plugin |
| `getPlayerData(player)` | Your module's part of a player's file. See [Player Data](Player-Data) |
| `getPlayerDataManager()` | Loading data for offline players |
| `getEconomy()` | Vault money. See [economy](#6-economy) |
| `getRegions()` | [Regions](Regions#for-developers) (ShaCore 1.3.0) |
| `registerRequirement(name, requirement)` | Adds your own [menu requirement](Menus-in-YAML#adding-your-own) (ShaCore 1.3.0) |

## 4. Configs

Extend `Config`, and read the values into fields in `loadValues()`:

```java
public final class KitsConfig extends Config {

    private int cooldownSeconds;
    private String claimedMessage;

    public KitsConfig(Module module) {
        super(module, "config.yml");
    }

    @Override
    protected void loadValues() {
        cooldownSeconds = getConfig().getInt("cooldown", 86400);
        claimedMessage = getConfig().getString("claimed-message", "&aYou claimed {kit}!");
    }

    public int getCooldownSeconds() {
        return cooldownSeconds;
    }

    public String getClaimedMessage() {
        return claimedMessage;
    }
}
```

- If your jar has a `config.yml` in `src/main/resources/`, it's copied to your module's folder the first time.
- `loadValues()` runs again on `/sc reload`, so your fields always match the file.
- Use `getConfig()` for anything else, and `save()` to write changes.

### Adding new settings in updates

When you add a setting in a new version, servers that already have a `config.yml` won't get it. Turn on jar defaults, and ShaCore adds any missing setting to the server's file, without touching settings they've changed:

```java
@Override
protected boolean useDefaultsFromJar() {
    return true;
}
```

> **Only for settings files.** Leave this off for data files, such as a `kits.yml` of saved kits. Otherwise anything you ship as an example comes back every time someone deletes it.

This needs ShaCore 1.2.0, so set `core-version: 1.2.0` in your `module.yml`. On older versions, give `getConfig()` a default in your code instead, as in the example above.

### Messages

`MessageFile` reads messages from your config, fills in `{placeholders}` and adds the prefix, so you don't need to write that yourself:

```yaml
menu:
  title: "&8Kits"
messages:
  prefix: "&8[&aKits&8] "
  claimed: "&aYou claimed &f{kit}&a!"
```

```java
MessageFile messages = new MessageFile(settings);

messages.send(player, "claimed", "kit", kit.name());
String title = messages.text("menu.title");
```

| Method | Does |
|---|---|
| `send(sender, key, ...)` | Sends `messages.<key>` with `messages.prefix` in front |
| `message(key, ...)` | Gives `messages.<key>` without the prefix |
| `text(path, ...)` | Gives any text in the file, such as `menu.title` |
| `lines(path, ...)` | Gives a list, such as lore |
| `MessageFile.fill(text, ...)` | Fills in `{placeholders}` in any text |

The values after the key come in pairs: `"kit", "Warrior", "time", "5m"` fills in `{kit}` and `{time}`. For messages at the top of the file instead of under `messages:`, use `new MessageFile(config, "")`. This also needs ShaCore 1.2.0.

You can have more than one config, such as `config.yml` for settings and `kits.yml` for data.

## 5. Scheduling tasks

Use your module's scheduler methods instead of `Bukkit.getScheduler()`. Any task still waiting or repeating is cancelled when the module stops, so a reload never leaves old timers running.

```java
runTask(() -> player.sendMessage("Next tick"));
runLater(() -> player.sendMessage("5 seconds later"), 20 * 5);
runTimer(this::spawnParticles, 0, 20);
runAsync(() -> saveToDatabase(stats));
```

| Method | Runs |
|---|---|
| `runTask(task)` | On the next tick |
| `runLater(task, delay)` | After `delay` ticks |
| `runTimer(task, delay, period)` | Every `period` ticks, starting after `delay` |
| `runAsync(task)`, `runAsyncLater(...)`, `runAsyncTimer(...)` | The same, off the main thread |

There are **20 ticks in a second**. Each method returns a `BukkitTask`, so you can still cancel one yourself.

> **Async tasks** are for slow work like databases and web requests. Don't touch players, worlds or inventories from them.

## 6. Economy

```java
EconomyService economy = getEconomy();
if (economy.isEnabled() && economy.withdraw(player, 50)) {
    player.sendMessage("Paid " + economy.format(50));
}
```

| Method | Does |
|---|---|
| `isEnabled()` | `true` if Vault and an economy plugin are installed |
| `getBalance(player)`, `has(player, amount)` | Checks money |
| `withdraw(player, amount)`, `deposit(player, amount)` | Takes or gives money. Returns `true` if it worked |
| `format(amount)` | Formats money the way the economy plugin does, such as `$1,000.00` |

Always check `isEnabled()` first. Your module should still work, or explain why it can't, when the server has no economy.

## 7. Build and test

```bash
mvn package
```

Copy the jar from `target/` into `plugins/ShaCore/modules/` and restart. Run `/sc modules` to check it loaded. If it didn't, the console says why.

### Building against your own ShaCore

To test changes to ShaCore itself, install it into your local Maven repository by running this in the ShaCore folder:

```bash
mvn install
```

Then use this dependency instead of the JitPack one:

```xml
<dependency>
    <groupId>dev.sha256</groupId>
    <artifactId>shacore</artifactId>
    <version>1.3.2</version>
    <scope>provided</scope>
</dependency>
```

The template has a `local` profile for this: `mvn package -Plocal`.

## Next steps

- [Commands in Code](Commands-in-Code)
- [Menus in Code](Menus-in-Code)
- [Events](Events)
- [Player Data](Player-Data)
- [Utilities](Utilities)

For complete examples, read the source of the [Warps](https://github.com/brandonlea/WarpModule) and [Homes](https://github.com/brandonlea/HomeModule) modules.
