# Events

ShaCore fires Bukkit events, so your plugin or module can react to menus and modules without changing them. They need **ShaCore 1.2.0** or newer.

Listen to them like any other Bukkit event: put an `@EventHandler` method in a `Listener`, and register it with `registerListener(...)` in your module.

## The events

| Event | Fires | Cancelling it |
|---|---|---|
| `MenuOpenEvent` | Before any menu opens, including menus made in code | Stops the menu opening |
| `MenuCloseEvent` | When a menu closes | |
| `MenuClickEvent` | When a player clicks an item they can use, in a menu from a file | Stops that item's actions |
| `MenuActionEvent` | Before each action or requirement runs, such as `command:` or `pay:` | Skips it and every action after it |
| `MenusLoadEvent` | After menus load, at startup and on `/sc reload` | |
| `RegionEnterEvent` | When a player goes into a [region](Regions) (ShaCore 1.3.0) | |
| `RegionLeaveEvent` | When a player goes out of a region, or quits inside it (ShaCore 1.3.0) | |
| `ModuleEnableEvent` | After a module starts | |
| `ModuleDisableEvent` | Before a module stops | |
| `ShaCoreReloadEvent` | After `/sc reload` | |

All of them fire **on the main thread**, so you can use the Bukkit API in your listener.

| Package | Events |
|---|---|
| `dev.sha256.shaCore.menu.event` | `MenuOpenEvent`, `MenuCloseEvent`, `MenuClickEvent`, `MenuActionEvent`, `MenusLoadEvent` |
| `dev.sha256.shaCore.region.event` | `RegionEnterEvent`, `RegionLeaveEvent` |
| `dev.sha256.shaCore.module.event` | `ModuleEnableEvent`, `ModuleDisableEvent` |
| `dev.sha256.shaCore.core.event` | `ShaCoreReloadEvent` |
| `dev.sha256.shaCore.player.event` | `PlayerFirstJoinEvent`. See [Player Data](Player-Data#first-join) |

## Menu events

### MenuOpenEvent

| Method | Gives you |
|---|---|
| `getPlayer()` | The player |
| `getMenuName()` | The menu's file name, such as `shop`. `null` for menus made in code |
| `getMenu()` | The menu itself. `null` for anvil menus from files |
| `setCancelled(true)` | Stops it opening |

Stop players opening the shop during a fight:

```java
@EventHandler
public void onOpen(MenuOpenEvent event) {
    if ("shop".equals(event.getMenuName()) && combat.isTagged(event.getPlayer())) {
        event.setCancelled(true);
        event.getPlayer().sendMessage("You can't shop during a fight.");
    }
}
```

### MenuCloseEvent

The same methods as `MenuOpenEvent`, without cancelling. Useful for saving something when a player closes your menu.

### MenuClickEvent

Fires when a player clicks an item they're allowed to use, in a menu built in game or from a file. It doesn't fire for locked items or empty slots.

| Method | Gives you |
|---|---|
| `getPlayer()`, `getMenu()`, `getMenuName()` | As above |
| `getSlot()` | The slot clicked |
| `getClick()` | The click type, such as `LEFT` or `SHIFT_RIGHT` |
| `getItem()` | The item clicked |
| `setCancelled(true)` | Stops that item's actions running |

Count clicks for statistics:

```java
@EventHandler
public void onClick(MenuClickEvent event) {
    stats.addClick(event.getMenuName(), event.getSlot());
}
```

### MenuActionEvent

Fires before each action and requirement in a list, such as `command:spawn`, `pay:100` or your own actions. It doesn't fire for `confirm`.

| Method | Gives you |
|---|---|
| `getPlayer()`, `getMenuName()` | As above. The menu name is `null` for actions run from code without one |
| `getAction()` | The action's name, such as `pay` |
| `getValue()` | What comes after the `:`, such as `100` |
| `setValue(text)` | Changes the value before the action runs |
| `setCancelled(true)` | Skips this action **and every action after it** in the list |

Give VIPs 20% off everything in menus:

```java
@EventHandler
public void onAction(MenuActionEvent event) {
    if (event.getAction().equals("pay") && event.getPlayer().hasPermission("vip.discount")) {
        double price = Double.parseDouble(event.getValue());
        event.setValue(String.valueOf(price * 0.8));
    }
}
```

> Cancelling stops the rest of the list on purpose. If a `pay:` is cancelled, the item after it shouldn't be given for free.

### MenusLoadEvent

`getMenuNames()` gives every menu that's loaded. Useful if your plugin needs to check menus it depends on exist.

## Module events

`ModuleEnableEvent` and `ModuleDisableEvent` have `getModule()`. Use them to work with another module only while it's running:

```java
@EventHandler
public void onEnable(ModuleEnableEvent event) {
    if (event.getModule().getName().equals("Warps")) {
        hookIntoWarps();
    }
}
```

`/sc reload` stops and starts every module, so both events fire then too.

## ShaCoreReloadEvent

Fires after `/sc reload` has finished. `getSender()` gives whoever ran it. Use it to reload your own plugin's settings at the same time.
