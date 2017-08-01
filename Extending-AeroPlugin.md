**Note**: Like all Aero implementations, using this is completely optional and up to you.

BukkitLib provides some helper methods for plugins. To have these added, simply replace `extends JavaPlugin` with `extends BukkitPlugin` in your class header.

In the next tutorials, we'll be working on a simple plugin to demonstrate how easy BukkitLib can be.

```java
package net.pravian.aerotest;

import java.util.logging.Logger;
import net.pravian.aero.plugin.AeroPlugin;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;

public class AeroTest extends AeroPlugin {

    @Override
    public void load() {
    }

    @Override
    public void enable() {
        // plugin.getVersion() is a new method from Aero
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

Previous: [[Getting Started]], Next: [[Logging with AeroLogger]]