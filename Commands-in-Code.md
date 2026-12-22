# Commands in Code

Each command is one class. ShaCore checks the arguments, converts them to the right type, tab-completes them and shows clear errors, so `execute` only contains what the command does.

## A simple command

```java
public class HealCommand extends BaseCommand {

    public HealCommand() {
        super("heal");
        permission("kits.heal");
        description("Heal yourself");
        playerOnly();
    }

    @Override
    protected void execute(CommandContext context) {
        Player player = context.player();
        player.setHealth(20);
        context.reply("&aYou've been healed.");
    }
}
```

Register it in your module's `onStart()`:

```java
registerCommand(new HealCommand());
```

You don't need a `plugin.yml`. ShaCore registers the command with the server.

## Settings

Call these in the constructor:

| Method | What it does |
|---|---|
| `super("name")` | The command's name |
| `aliases("a", "b")` | Other names for it |
| `permission("perm")` | The permission needed. Without one, anyone can use it |
| `description("text")` | Shown in the generated help list |
| `playerOnly()` | The console can't use it |
| `cooldown(seconds)` | How long a player waits between uses. `shacore.cooldown.bypass` skips it |
| `arg("name", type)` | An argument the player must give |
| `optionalArg("name", type)` | An argument the player can leave out |
| `sub(new OtherCommand())` | A subcommand |

> **Permissions:** a permission you choose is for operators only by default, until you give it to players. To make one available to everyone, register it in your module's `onStart()` with `PermissionDefault.TRUE`. The Warps and Homes modules do this for `warps.use` and `homes.use`.

## Arguments

```java
public GiveCommand() {
    super("give");
    permission("kits.give");
    arg("target", Args.player());
    arg("item", Args.enumOf(Material.class));
    optionalArg("amount", Args.integer(1, 64));
}

@Override
protected void execute(CommandContext context) {
    Player target = context.get("target");
    Material item = context.get("item");
    int amount = context.getOrDefault("amount", 1);
    target.getInventory().addItem(new ItemStack(item, amount));
    context.reply("&aGave " + amount + " " + item + " to " + target.getName());
}
```

If the player types something wrong, they get a message from `messages.yml`, such as "'abc' is not a valid number". If they leave out an argument, they see the usage line.

### Argument types

| Type | Accepts | Gives you |
|---|---|---|
| `Args.word()` | One word | `String` |
| `Args.text()` | The rest of the line | `String` |
| `Args.integer(min, max)` | A whole number within limits | `Integer` |
| `Args.decimal(min, max)` | A decimal number within limits | `Double` |
| `Args.bool()` | `true` or `false` | `Boolean` |
| `Args.player()` | An online player's name | `Player` |
| `Args.world()` | A world's name | `World` |
| `Args.choice("a", "b")` | One of a fixed list | `String` |
| `Args.choice(() -> list)` | One of a list that can change | `String` |
| `Args.enumOf(Type.class)` | Any value of an enum | That enum |

`Args.text()` takes everything left on the line, so it must be the last argument.

### Your own argument type

Implement `ArgumentType`. Return the value, or throw an `ArgumentException` with a message key:

```java
public final class KitArgument implements ArgumentType<Kit> {

    private final KitManager kits;

    public KitArgument(KitManager kits) {
        this.kits = kits;
    }

    @Override
    public Kit parse(CommandSender sender, String input) throws ArgumentException {
        Kit kit = kits.get(input);
        if (kit == null) {
            throw new ArgumentException("invalid-choice", "input", input, "choices", String.join(", ", kits.names()));
        }
        return kit;
    }

    @Override
    public List<String> suggest(CommandSender sender) {
        return kits.names();
    }
}
```

## The context

| Method | Gives you |
|---|---|
| `sender()` | Whoever ran the command |
| `isPlayer()` | `true` if a player ran it |
| `player()` | The player who ran it. Use with `playerOnly()` |
| `get("name")` | An argument's value |
| `getOrDefault("name", fallback)` | An optional argument's value, or the fallback |
| `has("name")` | `true` if an optional argument was given |
| `label()` | The name or alias the player typed |
| `reply("text")` | Sends a coloured message |
| `message("key", ...)` | Sends a message from ShaCore's `messages.yml`, with the prefix |

## Subcommands

```java
public class KitCommand extends BaseCommand {

    public KitCommand(KitsModule module) {
        super("kit");
        permission("kits.use");
        sub(new KitClaimCommand(module));
        sub(new KitCreateCommand(module));
        sub(new KitDeleteCommand(module));
    }

    @Override
    protected void execute(CommandContext context) {
    }
}
```

Running `/kit` on its own shows a help list generated from the subcommands' usage and descriptions. Players only see subcommands they have permission for.

A subcommand needs its own permission **and** its parent's. So `/kit create` with `permission("kits.create")` needs both `kits.use` and `kits.create`.
