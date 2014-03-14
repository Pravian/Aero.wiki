**Note**: Direct `PathContainer` methods only work with the `YamlConfig` class. If you're using the default Bukkit configuration setup, you can always use `getPath()` to get the path in string form.

Configs are cool for storing stuff but become a pest when you want to change the structure. Usually, doing so requires editing all files which access a particular section of a config followed by heavy bug testing to 
ensure everything still works.

Additionally, writing code which features reading or writing to a config can become complicated if you're accessing already implemented config sections.

BukkitLib features  