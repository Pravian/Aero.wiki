**Note**: Like all Aero functionality, using this is completely optional and up to you.

AeroLogger is an extension to the default Logger instance you obtain from the default plugin logger. It features some handy methods for logging, broadcasting (raw logging) and debugging. To obtain a AeroLogger instance, simply instantiate it like so: `AeroLogger logger = new AeroLogger(plugin);`. The parameter _plugin_ doesn't have to be an instance of AeroPlugin. It can be any plugin, so you can log as different plugins as well.

```java
package net.pravian.aerotest;

import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

public class AeroTest extends AeroPlugin {

    public AeroPlugin plugin;
    public AeroLogger logger;

    @Override
    public void load() {
        this.plugin = this;
        this.logger = new AeroLogger(plugin);
    }

    @Override
    public void enable() {
        
        logger.debug("Invisible message");
        logger.setDebugMode(true); // If debugmode is enabled, the logger will print .debug messages.
        logger.debug("Visible message");
        logger.setDebugMode(false);
        
        logger.rawInfo("Raw logging is plugin-independant");
        logger.rawDebug("Raw debugging also exists");
        
        logger.severe(new Exception()); // Aero will attempt to print the stacktrace from an exception.
        
        
        logger.info(plugin.getName() + " v" + plugin.getVersion() + " is enabled"); 
    }


    @Override
    public void disable() {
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
