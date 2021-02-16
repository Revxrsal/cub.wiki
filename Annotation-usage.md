This page goes through all annotations and an example of using each.

# @Command
This has 2 use cases:

 - **Used on class**: This will mark this class a root command, and methods or inner classes in that class can be subcommands for this command
 - **Used on methods**: Registers a root command directly.

Example on class:
```java
@Command("ore") // <--- here 
public class OresCommands {  
  
  @Subcommand("diamond")  
  public void giveDiamond(Player sender) {  
     sender.getInventory().addItem(new ItemStack(Material.DIAMOND_ORE));  
  }  
  
  @Subcommand("iron")  
  public void giveIron(Player sender) {  
     sender.getInventory().addItem(new ItemStack(Material.IRON_ORE));  
  }  
  
}
```
In which players can run `/ore diamond` and `/ore iron`. Running `/ore` will throw an invalid usage.

Example on method:
```java
@Command("heal")  
public void heal(CommandSubject sender, Player target) {  
  target.setHealth(20);  
  sender.reply("&aSuccessfully healed &e" + target.getName() + "&a.");  
}
```

# @Subcommand
This has 2 use cases:
- **Used on inner classes**: Note again, *inner*. This will treat all subcommands in that class as subcommands of that subcommand
- **Used on methods**

Example on methods:
```java
@Command("ores")  
public class OresCommands {  
  
  @Subcommand("diamond") // <--- here
  public void giveDiamond(Player sender) {  
     sender.getInventory().addItem(new ItemStack(Material.DIAMOND_ORE));  
  }  
  
  @Subcommand("iron") // <--- here
  public void giveIron(Player sender) {  
     sender.getInventory().addItem(new ItemStack(Material.IRON_ORE));  
  }  
  
}
```

Example on inner class:
```java
@Command("myplugin")
public class MainCommand {

    @Subcommand("game") // <--- here
    public static class GameCommands {

        @Subcommand("create")
        public void create(CommandSubject sender, String name) {
            // magically create a game
        }
    }
}
```
which results in `/myplugin game create <name>`

# @Description
Sets the description for a command. 

Accessible with **HandledCommand.getDescription()**.

# @Usage
Sets the appropriate usage for a command. 

Accessible with **HandledCommand.getUsage()**.

When not present, it will be automatically generated, with required parameters `<parameter>`, and optional parameters `[parameter]`.

# @Cooldown
Adds a cooldown for the command execution. This means this command can only be executed every X (minutes/hours/seconds/...), otherwise the sender will receive an error saying that they must wait.

# @Named
Gives the parameter a specific name. This can be used to override the compiler's auto-generated `arg<index>` names, or give the parameters names which cannot be accepted by the java compiler, such as those with space.

# @CatchInvalid
Added to classes to automatically catch invalid usages of the command. 

See [documentation](https://github.com/ReflxctionDev/cub/blob/master/common/src/main/java/io/github/revxrsal/cub/annotation/CatchInvalid.java) for more information.

# @ConditionEvaluator, @ValueResolver and @ContextResolver
These annotations are known as resolver annotations. 

They can be added to methods, each with a specific set of acceptable parameters (explained in each's javadocs), in which they return the appropriate value (or just check and throw exceptions)

```java
public final class CommandResolvers {

    @ValueResolver(Player.class)
    public static Player lookupPlayer(ArgumentStack args) {
        return Bukkit.getPlayer(args.pop());
    }

    @ConditionEvaluator("storm")
    public static void checkTime(BukkitCommandContext context) {
        Player player = context.getSubject().requirePlayer();
        if (!player.getWorld().hasStorm())
            throw new SimpleCommandException("You must be in a stormy world!");
    }

    @TabResolver("players")
    public static List<String> getPlayerList() {
        List<String> players = new ArrayList<>();
        for (Player player : Bukkit.getOnlinePlayers()) {
            players.add(player.getName());
        }
        return players;
    }

}
```

```java
BukkitCommandHandler commandHandler = BukkitCommandHandler.create(this);  
commandHandler.registerResolvers(CommandResolvers.class); // can be an instance.
```

(Player and tab are integrated by default, but that's how they'd look like)

# @Optional
Marks a parameter as optional, as in, it does not need to be specified for the command to succeed.

Due to limitations and simply the lots of "edge cases", this parameter only works if there are no parameters after it, or if all following parameters are also marked with \@Optional or \@Default.

If the parameter has no default value, it will be `null` when no value is supplied from the command.

# @Default
Adds a default value for a parameter, in case it was not supplied.


Due to limitations and simply the lots of "edge cases", this parameter only works if there are no parameters after it, or if all following parameters are also marked with \@Optional or \@Default.

# @Conditions
Marks the command as one that requires a certain set of conditions to be met before the actual command is invoked.

Conditions have IDs, which can be registered with `CommandHandler.registerCondition(id, condition)`, or with `@ConditionEvaluator` explained above.

# @Dependency
Marks a field as to be set with *dependency injection*. Dependencies can be registered with `CommandHandler.registerDependency(...)`, and will automatically be set in resolvers or commands.

By default, there are a few dependencies that are automatically registered:
- The plugin the command was registered for (in Bukkit)
- The JDA instance (in JDA)
- The PrintStream and the Scanner (in CLI)

# @Flag
Marks a parameter as a "flag". Flags are resolved differently; they are declared with `<flag prefix><flag name> <flag value>`, and do not need to come in a specific order; unlike how normal parameters are. For example:
`/ban Jeffry -reason "You're naughty!"`, which matches a `@Flag("reason") String reason`.

Flags also accept `@Default` and `@Optional` just like normal parameters.

# @PrivateCommand
A marker for commands as "private" or "secret". Accessible with `HandledCommand.isPrivate()`

This can be helpful in commands that are not supposed to be directly invokable, such as those in clickable chat components, or secret, dangerous admin commands.

# @RunAsync
Marks a command as to be executed *asynchronously*. These commands can return CompletionStages (or CompletableFutures) if applicable.

See [documentation](https://github.com/ReflxctionDev/cub/blob/master/common/src/main/java/io/github/revxrsal/cub/annotation/RunAsync.java) for more information.

# @Single
Marks a parameter **that is the last in the command** to only accept 1 word as the input.

Normally, the last parameter can consume the rest of the arguments. Resolvers can use `ArgumentStack.popForParameter(CommandParameter)` to pop the appropriate string for that parameter.

# @Switch
Marks a **boolean** parameter as a switch. Switches are basic boolean parameters, and their value is their presence. They can be declared in the command as `<switch prefix><switch name>`, for example `@Switch("silent") boolean silent` would be declared as `-silent`. If `-silent` is not present, it will be false, otherwise true.