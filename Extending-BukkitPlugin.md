**Note**: Make sure you are [initializing BukkitLib](https://github.com/Pravian/BukkitLib/wiki/Getting-Started#important-initializing-bukkitlib) before using it!

**Note**: Like all BukkitLib implementations, using this is completely optional and up to you.

BukkitLib provides some helper methods for plugins. To have these added, simply replace ```extends JavaPlugin``` with ```extends BukkitPlugin``` in your class header.

<dl>
  <dt>getVersion()</dt>
  <dd>String - Returns the version of this plugin.</dd>

  <dt>getAuthors()</dt>
  <dd>List<String> - Returns the authors of this plugin.</dd>
  
  <dt>getAuthor()</dt>
  <dd>String - Returns the first author of this plugin.</dd>
  
  <dt>register(Listener listener)</dt>
  <dd>boolean - Registers an event-listener. Returns true if the listener registered correctly.</dd>
  
  <dt>register(Class<? extends Listener> listener)</dt>
  <dd>boolean - Registers an event-listener. Returns true if the listener registered correctly. Assumes the listener class takes no parameters.</dd>
</dl>