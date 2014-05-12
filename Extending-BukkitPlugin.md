***
### IMPORTANT: Initializing BukkitLib
Before any other calls to BukkitLib classes and methods, you should first initialize BukkitLib. This is incredibly easy to do but should _always_ be done.

In your main plugin class. Navigate to your ```onEnable()``` method. Anywhere you like, add ```BukkitLib.init(this)```. This sets BukkitLib up to use and starts the internal metrics.

*** 

**Note**: Make sure you are [initializing BukkitLib](https://github.com/Pravian/BukkitLib/wiki/Getting-Started#important-initializing-bukkitlib) before using it!

**Note**: Like all BukkitLib implementations, using this is completely optional and up to you.

BukkitLib provides some helper methods for plugins. To have these added, simply replace `extends JavaPlugin` with `extends BukkitPlugin` in your class header.

In the next tutorials, we'll be working on a simple plugin to demonstrate how easy BukkitLib can be.

```java
package net.pravian.bukkitlibtest;

import java.util.logging.Logger;
import net.pravian.bukkitlib.BukkitLib;
import net.pravian.bukkitlib.implementation.BukkitPlugin;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

public class BukkitLibTest extends BukkitPlugin {

    public BukkitLibTest plugin;
    public Logger logger;

    @Override
    public void onLoad() {
        this.plugin = this;
        this.logger = plugin.getLogger();
    }

    @Override
    public void onEnable() {
        BukkitLib.init(plugin); // Initialize BukkitLib
        
        // plugin.getVersion() is a new method from BukkitPlugin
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

Previous: [[Getting Started]], Next: [[Logging with BukkitLogger]]