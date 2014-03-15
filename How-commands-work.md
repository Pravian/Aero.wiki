**Note**: All of BukkitLib's command classes are stored in **net.pravian.bukkitlib.command**.

One of BukkitLib's core features is Command-Handling. Hence, the features BukkitLib commands have are extensive and thus we've made it incredibly easy to make complicated commands with relatively few lines of code.

When a command is being handled by the CommandHandler instance, it attempts to load it's corresponding class in the package the command handler was set up with. After which, it creates an instance of the class and casts it to **BukkitCommand**. Hence, all commands should extend BukkitCommand and override its only abstract method: `public boolean run(CommandSender commandSender, Command command, String commandLabel, String[] args)`.

The class has one special annotation as a prefix to the class header: **CommandPermissions**. Following is an example usage of the annotation and the header.

```java
@CommandPermissions(source = SourceType.ANY, permission = "test.awesome")
public class Command_test extends BukkitCommand<BukkitLibTest> {
```

The annotation has two optional parameters: source and permission. The source dictates from which sender this command may be executed as. There are three possible values: `SourceType.ANY` (**default**), `SourceType.CONSOLE` and `SourceType.PLAYER`. If a sender may not use a command, the appropriate message is returned as specified in the command handler. The permission value is also optional and defines the permission that the sender must have to execute the command. Note that the console has every permission. Very much like the source type, the appropriate permission message is returned if the sender does not have the required permission. You also have the option to store permission using `PermissionHolder`. More on that later.

BukkitLib provides various helper methods and fields which you can make use of in your command. Below is an example class demonstrating the key features.

```java
// CommandPermissions: the source indicates who may use the command (CONSOLE, PLAYER, ANY), the 
@CommandPermissions(source = SourceType.ANY, permission = "test.awesome")

// Type safety automatically casts "plugin" which is a type of Plugin, to BukkitLibTest (the main plugin).
public class Command_test extends BukkitCommand<BukkitLibTest> {

    @Override
    public boolean run(CommandSender commandSender, Command command, String commandLabel, String[] args) {
        if (args.length != 1) {
            return showUsage(); // Quick return syntax: Works with some methods for ease of use
        }

        // getPlayer checks online players by partial case insensitive and display name.
        // There is a similar method for offline players: getOfflinePlayer(String)
        final Player player = getPlayer(args[0]); 

        if (player == null) {
            msg("Player not found!");
            return true;
        }

        if (isConsole()) { // Validates if the command sender is the console.
            
            // Messages a specific player
            msg(player, ChatColor.DARK_PURPLE + "The console thinks you are awesome!");

            // Alternative notation for ChatColors
            msg(player, "You really should be proud of yourself!", ChatColor.GOLD);

            // Messages the command sender, defaults to ChatColor.GRAY
            msg("Told " + player.getName() + " what he means to you");
            
        } else {
            
            if (player.hasPermission("test.cannotbeawesome")) { // Some players can not be hugged
                return noPerms();
            }
            
            msg(player, ChatColor.DARK_PURPLE + commandSender.getName() + " thinks you are awesome!");

            msg("Told " + player.getName() + " what he means to you");
        }
        
        // Server and Plugin instances are available
        server.getName();
        plugin.getVersion(); // Instance of BukkiLibTest, see class parameter for type safety

        return true;
    }
}
```

Note that by use of the parameter BukkitCommand has, we can automatically cast to the correct plugin type. This is extremely handy when your plugin class holds a few helper methods or fields which commands need to use. By default, the command defaults to a type of `Plugin`.

Previous: [[Setting up the CommandHandler]], Next: [[Permissions with PermissionsHolder]]