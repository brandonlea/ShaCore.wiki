# Menus in Code

For menus that change for each player, such as a list of their homes, build them in Java. ShaCore cancels clicks for you and tracks which menu each player has open.

## A basic menu

```java
public class SettingsMenu extends Menu {

    public SettingsMenu(Player player) {
        super("&8Settings", GuiType.HOPPER, 1, player);
    }

    @Override
    protected void setItems() {
        getInventory().setItem(2, new ItemBuilder(Material.COMPARATOR).name("&eSettings").build());
    }

    @Override
    public void handleClick(InventoryClickEvent event) {
        if (event.getRawSlot() == 2) {
            getPlayer().sendMessage("Clicked settings");
        }
    }

    @Override
    public void handleDrag(InventoryDragEvent event) {
    }
}
```

Open it with:

```java
new SettingsMenu(player).open();
```

- The constructor takes the title, the [menu type](Menu-Editor#menu-types), the number of rows (only used for chests) and the player.
- `setItems()` fills the menu when it opens.
- Clicks are cancelled for you. Override `cancelClicks()` to return `false` for a menu players can take items from.

> **Opening another menu from a click?** Do it on the next tick with your module's `runTask(...)`. Opening a menu in the middle of a click can cause items to glitch.

## Paginated menus

`PaginatedMenu` splits a long list across pages, with arrows in the bottom row.

```java
public class KitMenu extends PaginatedMenu<Kit> {

    private final KitManager kits;

    public KitMenu(KitManager kits, Player player) {
        super("&8Kits", 6, player);
        this.kits = kits;
    }

    @Override
    protected List<Kit> getEntries() {
        return kits.getAll();
    }

    @Override
    protected ItemStack createItem(Kit kit) {
        return new ItemBuilder(kit.icon()).name("&a" + kit.name()).build();
    }

    @Override
    protected void onEntryClick(Kit kit, InventoryClickEvent event) {
        kits.claim(getPlayer(), kit);
    }
}
```

You give it three things: the entries, how to draw one, and what happens when one is clicked. ShaCore does the pages.

| Override | Default |
|---|---|
| `getEntrySlots()` | Every slot except the bottom row |
| `getPreviousSlot()`, `getNextSlot()` | Bottom-left and bottom-right |
| `getPreviousButton()`, `getNextButton()` | Arrows showing the page number |
| `setControls()` | Nothing. Put extra items here, such as a close button or an info book |

- The arrows only show when there's another page.
- Call `update()` to redraw after the list changes, or `setPage(n)` to jump to a page.
- Paginated menus need at least 2 rows.

To react to different clicks, check `event.getClick()` in `onEntryClick`:

```java
if (event.getClick() == ClickType.SHIFT_RIGHT) {
    deleteKit(kit);
}
```

## Confirm menus

Ask "Are you sure?" before something that can't be undone:

```java
new ConfirmMenu(getPlugin(), "&8Delete " + kit.name() + "?", player)
        .info(new ItemBuilder(kit.icon()).name("&e" + kit.name()).build())
        .onConfirm(() -> kits.delete(kit))
        .onCancel(() -> player.sendMessage("Kept your kit"))
        .open();
```

- `info(item)` shows an item in the middle, so the player knows what they're confirming.
- Closing the menu counts as cancelling.
- `confirmItem(...)` and `cancelItem(...)` change the two buttons.

## Asking for text

An anvil the player types into:

```java
new AnvilInput(getPlugin(), player)
        .title("&8Name your kit")
        .text("")
        .left(new ItemBuilder(Material.NAME_TAG).build())
        .result(new ItemBuilder(Material.LIME_DYE).name("&aCreate {input}").build())
        .onSubmit(text -> kits.create(player, text))
        .onCancel(() -> player.sendMessage("Cancelled"))
        .open();
```

`{input}` in the result item shows what they're typing.

## Opening a menu from a file

To open a menu that a server owner built in game or in YAML:

```java
ShaCore shaCore = (ShaCore) getPlugin();
shaCore.getMenuRegistry().open("shop", player);
```

## Adding your own actions and requirements

Server owners can use your actions in their menus, the same way as `command:` or `pay:`.

```java
MenuRegistry menus = ((ShaCore) getPlugin()).getMenuRegistry();

menus.registerAction("kit", (player, kitName) -> kits.claim(player, kitName));
menus.registerCondition("level", (player, value) -> player.getLevel() >= Integer.parseInt(value));
```

Server owners can then write:

```yaml
actions:
  - "level:10"
  - "kit:starter"
```

A requirement that returns `false` stops the actions after it.
