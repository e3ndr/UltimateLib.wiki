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
	<version>master-SNAPSHOT</version>
</dependency>
```

Now that we have the plugin on our buildpath we can make our classes and yaml file.

Create a file in your resources folder called "ultimate.yml" and fill it with this:
```yml
name: ExamplePlugin
main: cf.e3ndr.UltimateLib.Example.Plugin
color: '&5'
```

Create a class under "cf.e3ndr.UltimateLib.Example" named "Plugin" that extends "UltimatePlugin" and fill it with this:
```java
	@Override
	protected void pluginEnable(UltimateLib lib) {
		this.getLogger().println("Hello I\'m the Example plugin wrapped under UltimateLib!");
		this.registerCommand("", new String[] {"test", "testplugin"}).setExecutor(new CommandExec());
	}
	
	@Override
	protected void pluginDisable(UltimateLib lib) {
		this.getLogger().println("Goodbye!");
	}
```

While you're at it create a class called "CommandExec" that implements "CommandExec" and fill it with this:
```java
 	@Override
	public boolean onCommand(WrappedPlayer executor, String alias, String[] args) {
		executor.sendMessage("Hello " + executor.getName() + "!");
		return true;
	}
```

Compile and put both the Example plugin and the UltimateLib jar into your bukkit plugins folder and start the server and run `/test`!