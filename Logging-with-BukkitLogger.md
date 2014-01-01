**Note**: Make sure you are [initializing BukkitLib](https://github.com/Pravian/BukkitLib/wiki/Getting-Started#important-initializing-bukkitlib) before using it!

**Note**:: Like all BukkitLib implementations, using this is completely optional and up to you.

BukkitLogger is an extension to the default Logger instance you obtain from `plugin.getLogger()`. It features some handy methods for logging, broadcasting (raw logging) and debugging. To obtain a BukkitLogger instance, simply instantiate it like so: `final BukkitLogger logger = new BukkitLogger(plugin);`. The parameter _plugin_ doesn't have to be an instance of BukkitPlugin. It can be any plugin, so you can log as different plugins as well.

```java
package net.pravian.bukkitlibtest;

import net.pravian.bukkitlib.BukkitLib;
import net.pravian.bukkitlib.implementation.BukkitLogger;
import net.pravian.bukkitlib.implementation.BukkitPlugin;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

public class BukkitLibTest extends BukkitPlugin {

    public BukkitLibTest plugin;
    public BukkitLogger logger;

    @Override
    public void onLoad() {
        this.plugin = this;
        this.logger = new BukkitLogger(plugin);
    }

    @Override
    public void onEnable() {
        BukkitLib.init(plugin);
        
        logger.debug("Invisble message");
        logger.setDebugMode(true); // If debugmode is enabled, the logger will print .debug messages.
        logger.debug("Visible message");
        logger.setDebugMode(false);
        
        logger.rawInfo("Raw logging is plugin-independant");
        logger.rawDebug("Raw debugging also exists");
        
        logger.severe(new Exception()); // BukkitLib will attempt to print the stacktrace from an exception.
        
        
        logger.info(plugin.getName() + " v" + plugin.getVersion() + " is enabled"); 
    }


    @Override
    public void onDisable() {
        logger.info(plugin.getName() + " is disabled");
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String commandLabel, String[] args) {
        // Todo: Command Handling
        return false;
    }
}
```
Previous: [[Extending BukkitPlugin]], Next: [[Config Handling]]
