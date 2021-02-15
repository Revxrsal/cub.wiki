# Resolvers
Resolvers are basic functional interfaces to fetch values for parameters.

Resolvers are 2 types:
- **Context resolvers**: These resolve their value from the *command context*. i.e they do not need the command arguments. An example would be to access the player's current session.
- **Value resolvers / Type resolvers**: These resolve their value essentially from command arguments. An example would be a target player.

# ContextResolvers
Say we have a `PlayerSession` object, which we fetch from the command sender using our awesome SessionFactory.

```java
commandHandler.registerContextResolver(PlayerSession.class, (args, subject, parameter) -> {  
  return SessionFactory.getSession(((BukkitCommandSubject) subject).requirePlayer());  
});
```

Then we can access the session directly,
```java
  
@Command("stuff")  
public void doStuff(Player sender, PlayerSession session, ... ) {  
  // do awesome stuff with our session  
}
```

# ValueResolvers
Say we have a list of kits, and want to get the value by the name.

```java
commandHandler.registerTypeResolver(Kit.class, (args, subject, parameter) -> KitManager.getKit(args.popForParameter(parameter))); // can also use args.pop() if we don't want to concatenate strings for non-single params
```

Then we will have our `Kit`s fetched right away.

```java
@Command("kit")  
public class KitCommands {  
  
  @Subcommand("edit")  
  public void editKit(Player sender, Kit kit, ...) {  
    // edit the kit :D  
  }  
}
```