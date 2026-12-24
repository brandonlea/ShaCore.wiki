# Regions

A region is an area of your world that can make things happen: open a shop, teleport players through a portal, or welcome them to spawn. You don't need any code, or any other plugin.

> **Regions don't protect blocks.** To stop building or PvP, use a plugin such as WorldGuard. You can use both in the same place.

## Make a region

1. Run `/sc region wand`.
2. **Left-click** a block for corner 1, and **right-click** another for corner 2. A yellow outline shows your selection while you hold the wand.
3. Run `/sc region create market`.

Your selection includes the height, so pick one corner low and one high. To cover every height, use `/sc region create market full`.

## Move or resize a region

1. Select two new corners with the wand.
2. Run `/sc region redefine market`, or `/sc region redefine market full` to cover every height.

Its actions, cooldown and colour stay the same. This needs ShaCore 1.3.2.

## Make something happen

Run `/sc region edit market` and click **When players enter**, or use a command:

```
/sc region enter market message:&aWelcome to the market!; open:shop
/sc region leave market message:&7Come back soon.
```

Separate actions with `;`. Regions use the same [actions](Menus-in-YAML#actions) and [requirements](Menus-in-YAML#in-an-action-list) as menus.

### A portal

```
/sc region enter portal title:&bThe Mine; command:warp mine
```

### A paid VIP portal

```
/sc region enter vip has-permission:portal.vip; pay:100; command:warp vip
```

If a requirement fails, everything after it is skipped.

### A daily reward

```
/sc region enter reward give-money:100; sound:entity.player.levelup
```

Then set the cooldown to `1d` in `/sc region edit reward`.

> **Always set a cooldown when you give money or items.** Without one, players can walk in and out to collect again and again.

## The region editor

`/sc region edit` lists every region. Click one, or run `/sc region edit <name>`:

| Button | What it does |
|---|---|
| When players enter, When players leave | Sets the actions |
| Cooldown | How long before the actions can run again for the same player, such as `30s`, `5m` or `1d` |
| Redefine area | Moves the region to your wand selection. Right-click to also cover every height |
| Outline colour | Gives the region its own colour |
| Show outline on enter | Turns the outline on or off for players walking in |
| Show me the outline | Shows it to you for 30 seconds |
| Delete region | Asks you first |

Cooldowns are saved, so rejoining or restarting the server doesn't reset them. Enter and leave have separate cooldowns. The cooldown starts even if a requirement then fails.

## Outlines

Players see a region's outline for 10 seconds when they walk in. Only that player sees it, and only the parts within 24 blocks. A line also follows the border at their own height, so tall regions are easy to see from the ground.

Change the default colour and time, or turn it off for every region, in [config.yml](Configs-and-Messages#configyml).

## Good to know

- Enter actions also run when a player joins, respawns or teleports into the region.
- Leave actions don't run when a player quits.
- Regions can overlap. Each one runs its own actions.

## The file

Regions are saved in `plugins/ShaCore/regions.yml`. After editing it, run `/sc reload`.

```yaml
regions:
  market:
    world: world
    min: [0, 60, 0]
    max: [20, 80, 20]
    enter:
      - "message:&aWelcome to the market!"
      - "open:shop"
    leave:
      - "message:&7Come back soon."
    cooldown: 30
    color: "#ffaa00"
    show-on-enter: true
```

## For developers

Use `getRegions()` in a module, or `ShaCore.get().getRegions()` in a plugin. You need ShaCore 1.3.0:

```java
Region region = Region.between("arena", firstBlock, secondBlock);
getRegions().save(region);
getRegions().show(player, region, 15);
boolean inArena = region.contains(player.getLocation());
```

`RegionEnterEvent` and `RegionLeaveEvent` have `getPlayer()` and `getRegion()`. See [Events](Events).
