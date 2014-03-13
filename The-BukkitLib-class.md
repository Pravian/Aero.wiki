BukkitLib's main class `BukkitLib` has a few methods and fields which may come in use at some point. They're usually only of use to advanced developers, but helpful either way. Below is a list of possible usages.

```java
// Disables metrics in the given plugin.
// Note that this disables all metrics functionality in BukkitLib.
// Not reccomended.
BukkitLib.explictDisableMetrics(plugin);

// Initializes Bukkitlib. You should be familiar with this one.
BukkitLib.init(plugin);

// Some fields and getters

logger.info(BukkitLib.NAME); // BukkitLib

logger.info(BukkitLib.AUTHOR); // Prozza

logger.info(BukkitLib.getBuildDate()); // eg. 03/12/2014 10:25 PM

logger.info(BukkitLib.getVersion()); // eg. 1.3

logger.info(BukkitLib.getBuildNumber()); // eg. 98

logger.info(BukkitLib.getFullVersion()); // eg. 1.3.98

logger.info(BukkitLib.isInitialized()); // True if BukkitLib has been initialized.

logger.info(BukkitLib.isExplicitMetricsDisabled(plugin)); // True for this plugin.
```