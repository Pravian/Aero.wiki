**Note**: Like all BukkitLib implementations, using this is completely optional and up to you.

Config handling is incredibly easy with BukkitLib and is is one of its key features. Nearly everything is automatic and thus this is beneficial in plugin environments.

YAML configs are managed with instances of the class `YamlConfig`. This is a sub-implementation of the `YamlConfiguration` class present in Bukkit itself and therefore features all its methods such as `.getString(path)` and `getStringList(path)`.

`YamlConfig` Features:
* Easy loading and saving
* (Optional) Defaults to config in plugin jar
* (Optional) Automatically copies defaults to plugin folder
* Comments in config files are preserved (As long as the config isn't written to).
* Saving and loading [[Serializable Objects]]

Here's a quick example:

```java
Plugin plugin;
YamlConfig config;
YamlConfig notchConfig;

@Override
public void onEnable() {
    plugin = this;
    
    // Creates a new configuration, loading defaults from "config.yml" in the java archive.
    config = new YamlConfig(plugin, "config.yml");
    
    // Copies the config if nonexistant, loads it for use.
    config.load();
    String donalds = config.getString("mac");

    // This won't copy defaults from the jar file.
    // The location is relative to the plugin-specific folder.
    notchConfig = new YamlConfig(plugin, "players/notch.yml", false);
    
    if (notchConfig.exists()) { // Validates if the config exists
      notchConfig.load();
      notchConfig.setInt("level", 9001);
      notchConfig.save(); // Saves the config
    }
}
```




**config.yml** In the default package.

```yaml
#################################
# BukkitLibTest 1.0 Config file #
#################################

debug: true
```