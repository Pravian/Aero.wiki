**Note**: All the original classes for Metrics were refractored into seperate classes for code visibility.

Metrics is provided by BukkitLib for ease of use. Usage is like you would expect:

```java
import net.pravian.bukkitlib.metrics.Graph;
import net.pravian.bukkitlib.metrics.Metrics;
import net.pravian.bukkitlib.metrics.Plotter;
...

public class BukkitLibTest extends BukkitPlugin {
    ...
    @Override
    public void onEnable() {
        ...
        try {
            final Metrics metrics = new Metrics(plugin);

            final Graph coolnessLevel = metrics.createGraph("Coolness Level");
            
            coolnessLevel.addPlotter(new Plotter() {

                @Override
                public int getValue() {
                    return 5; // Could be a dynamic value.
                }
                
            });
            
            metrics.start();
        } catch (IOException ex) {
            plugin.logger.warning("Failed to submit metrics");
        }
    }
}
```

There are however some helpful plotters which are covered in the next tutorial.

Previous: [[PlayerLobby]], Next: [[Custom Plotters]]