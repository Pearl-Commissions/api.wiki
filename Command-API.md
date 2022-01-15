Command API for bungeecord and spigot

# Classes
Here is a list of classes and methods / fields for this package

### PearlCommand
* execute(PearlSender sender, String label, String[] args);
* List<String> tabComplete(PearlSender sender, String label, String[] args);
* addArgument(String name, PearlCommand command) -> Add command argument (Every argument must extends PearlCommand class)
* String getName() -> Return the command name
* boolean isPlayerOnly() -> True if command need a player to be executed
* String getPermission()
* String[] getAliases()
* setPlayersOnly(boolean playersOnly) -> Define if command need a player to be executed
* setPermission(String permission)
* setAliases(List<String> aliases)
* setAliases(String[] aliases)
* String getPermissionMessage() -> Returned message if a player doesn't have the permission to execute the command
* setPermisionMessage(String message)
* Map<String, PearlCommand> getArgumentMap()
* Map<String, PearlCommand> getAliasMap()

### PearlCommandManager
* void registerCommands(String fallbackPrefix, PearlCommand[] commands) -> Register commands (with a fallback prefix for spigot)

### PearlSender
* String getName()
* UUID getUniqueId()
* sendMessage(String message)
* boolean hasPermission()
* Player getBukkitPlayer() -> Return a bukkit player if command is executed on spigot
* ProxiedPlayer getProxyPlayer() -> Return a proxied player if command is executed on bungeecord
* CommandSender getBukkitSender() -> Return bukkit command sender if command is executed on spigot
* CommandSender getProxySender() -> Return a proxy command sender if command is executed on spigot
* boolean isPlayer() -> True if command sender is an instance of ProxiedPlayer (bungee) or Player (bukkit)

# Examples
### Create a Command
```java
public class ExampleCommand extends PearlCommand {

    public ExampleCommand() {
        super("example");

        this.setAliases("exampleCommand", "excmd");
        this.setPlayersOnly(true);
        this.setPermission("player.use");
        this.setPermissionMessage("§cNo permission.");
    }

    @Override
    public void execute(PearlSender sender, String label, String[] args) {
        Player player = sender.getBukkitPlayer(); // PearlSender#getProxyPlayer() on bungeecord
        player.sendMessage(ChatColor.RED + "Your gamemode: " + player.getGameMode().name());
    }
}
```
### Create Command Argument
Command Arguments are automatically added in tab completers
```java
public class ExampleCommand extends PearlCommand {

    public ExampleCommand() {
        super("example");

        this.addArgument("argument1", new ExampleArgument());
    }

    @Override
    public void execute(PearlSender sender, String label, String[] args) {
        sender.sendMessage("§cHi !");
    }
}
```
###
The "args" array is resized for every arguments:
###
In the following command argument, if someone type "example argument1 Hello",
###
It will return "Hello" instead of "argument1"

```java
public class ExampleArgument extends PearlCommand {

    public ExampleArgument() {
        super("argument1");
    }

    @Override
    public void execute(PearlSender sender, String label, String[] args) {
        sender.sendMessage("§aYou entered: " + args[0]); // will return what the player typed after /example argument1
    }
}
```

### Register a Command
```java
PearlAPI.getInstance().getCommandManager().registerCommands("examplePlugin", new ExampleCommand1(), new ExampleCommand2());
```