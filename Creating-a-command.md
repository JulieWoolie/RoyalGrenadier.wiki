To create a command, create a class that extends AbstractCommand, specify the name of the command and the plugin creating it in the super constructor like so:
````java
public class CoolCommand extends AbstractCommand {
	public CoolCommand(String name, Plugin plugin){
		super(name, plugin);
	}
}
````
In the constructor you can also specify other attributes about the command as such:
````java
public class CoolCommand extends AbstractCommand {
	public CoolCommand(String name, Plugin plugin){
		super(name, plugin);

		setPermission("command.permission");
		setAliases("name1", "name2");
	}
}
````
To let the game know the command exists, it must be registered, which can be done by simply calling the ```` register(); ```` method like so:
````java
public class CoolCommand extends AbstractCommand {
	public CoolCommand(String name, Plugin plugin){
		super(name, plugin);

		setPermission("command.permission");
		setAliases("name1", "name2");
		
		register();
	}
}
````
With the constructor done, the class must implement the ```` createCommand(BrigadierCommand command)```` method, which is used to create the command logic.

Note that RoyalGrenadier uses a custom command sender class called [CommandSource](https://github.com/BotulToxin/RoyalGrenadier/blob/main/src/main/java/net/forthecrown/grenadier/CommandSource.java). As such checks like `CommandSource instanceof Player` will not function, use `CommandSource.asPlayer()` to get a player from the sender, this will automatically check that the sender is a player and send a message to all non player senders.

For example, a command which sends the sender a simple message would look like so:
````java
public class CoolCommand extends AbstractCommand {
	public CoolCommand(String name, Plugin plugin){
		super(name, plugin);

		setPermission("command.permission");
		setAliases("name1", "name2");
		
		register();
	}

	protected void createCommand(BrigadierCommand command){
		command.executes(context -> { //context is CommandContext, the lambda here is the Command<S> class, with only one method: run(CommandContext<S>)
			CommandSource sender = context.getSource();

			sender.sendMessage("You look lovely!");
			return 0; //Commands must always return a value, it doesn't matter what value lol
		})
	}
}
````
Now all that's left is to instantiate the class itself, which in this case is: ````new CoolCommand("coolio", plugin); ````

Another example can be seen [here](https://github.com/BotulToxin/RoyalGrenadier/blob/main/Grenadier/src/main/java/net/forthecrown/royalgrenadier/CommandExample.java).
