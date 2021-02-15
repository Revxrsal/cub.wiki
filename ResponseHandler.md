# ResponseHandler
ResponseHandler allows us to handle the results returned from command method invocations.

```java
    @Command("heal")
    //     v----v the response we handle
    public String heal(Player sender, @Default("me") Player target) {
        target.setHealth(20);
        return "You have been successfully healed!";
    }
```

Responses can also be wrapped with CompletionStages or CompletableFutures:
```java
@Command("somethingheavy")  
public CompletableFuture<String> doSomethingHeavy(BukkitCommandSubject sender) {  
  return CompletableFuture.completedFuture("Finished!");  
}
```

## Registering response handlers
Registering response handlers can be done with `CommandHandler.registerResponseHandler(response type, response handler)`:

```java
BukkitCommandHandler commandManager = BukkitCommandHandler.create(this);
commandManager.registerResponseHandler(String.class, (response, subject, command, context) -> context.getSubject().reply(response));
```