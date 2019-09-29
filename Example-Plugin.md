Welcome to the UltimateLib wiki!

Here is an example plugin:

Maven:
```xml
<repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
</repository>

<dependency>
	<groupId>com.github.e3ndr</groupId>
	<artifactId>UltimateLib</artifactId>
	<version>-SNAPSHOT</version>
</dependency>
```

Now that we have the plugin on our buildpath we can make our classes and yaml file.

Create a file in your resources folder called "ultimate.yml" and fill it with this:
```yml
name: ExamplePlugin
main: cf.e3ndr.UltimateLib.Example.Plugin
color: '&a'
version: '1'
```

Create a class under "cf.e3ndr.UltimateLib.Example" named "Plugin" that extends "UltimatePlugin" and fill it with this:
```java
	@Override
	protected void pluginEnable(UltimateLib lib) {
		this.getLogger().println("Hello I\'m the Example plugin wrapped under UltimateLib!");
		this.registerCommand("", new String[] {"test", "testplugin"}).setExecutor(new CommandTest());
	}
	
	@Override
	protected void pluginDisable(UltimateLib lib) {
		this.getLogger().println("Goodbye!");
	}
```

While you're at it create a class called "CommandTest" that implements "CommandExec" and fill it with this:
```java
 	@Override
	public boolean onCommand(WrappedPlayer executor, String alias, String[] args) {
		executor.sendMessage("Hello " + executor.getName() + "!");
		return true;
	}
```

Compile the plugin and put it in `<server dir>/UltimateLib/plugins/` (putting it in the normal plugins folder works but Bukkit will throw errors as it tries to load it as a Bukkit plugin.) Make sure to include UltimateLib and then when the server starts run `/test`!