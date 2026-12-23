# Installing

This takes about two minutes.

## 1. Check your server

You need **Spigot 1.21.11** or a fork of it such as **Paper**, running on **Java 21 or newer**.

Not sure which Java you have? Look at the first lines of your server console when it starts, or ask your host.

## 2. Install ShaCore

1. Download `shacore-1.3.1.jar` from the [releases page](https://github.com/brandonlea/ShaCore/releases/latest).
2. Stop your server.
3. Put the jar in your server's `plugins` folder.
4. Start the server.

ShaCore creates a `plugins/ShaCore/` folder the first time it starts.

## 3. Check it worked

Run this in game or in the console:

```
/sc modules
```

You should see a message listing the loaded modules. It's empty for now, and that's fine.

If the command isn't found, look at the console for an error when the server starts. The most common cause is an old Java version. See the [FAQ](FAQ).

## 4. Add modules (optional)

1. Download a module, such as [Warps](Warps) or [Homes](Homes).
2. Put its jar in **`plugins/ShaCore/modules/`**. Not in `plugins/`.
3. Restart the server.
4. Run `/sc modules` again. The module should be listed.

> **Tip:** Modules go inside ShaCore's folder, not the normal plugins folder. If you put one in `plugins/`, the server will show an error because it isn't a normal plugin.

## 5. Add Vault and PlaceholderAPI (optional)

ShaCore works without these. Add them if you want:

- **[Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin** such as EssentialsX: menus can charge players, pay them and show their balance. See [Economy and Placeholders](Economy-and-Placeholders).
- **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/):** every PlaceholderAPI placeholder works in menus.

## The ShaCore folder

After a while, ShaCore's folder looks like this:

```
plugins/ShaCore/
├── messages.yml      every ShaCore message, which you can edit
├── menus/            one file for each menu you make
├── players/          one file for each player who has joined
└── modules/
    ├── Warps.jar     a module
    └── Warps/        that module's config and data
```

## Updating

1. Stop the server.
2. Replace the old ShaCore jar with the new one. Don't keep both.
3. Start the server.

Your menus, messages and player data are kept. Read the [Changelog](Changelog) first to see what changed.

## Next step

[Make your first menu](Your-First-Menu).
