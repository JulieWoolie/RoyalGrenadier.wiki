
Brigadier uses the ````ArgumentType<T>```` interface to parse arguments.

The RoyalGrenadier has the following inbuilt argument type wrappers for vanilla types

| NMS Type | Grenadier Type | parse returns |
|--|--|--|
| ArgumentEntity | EntityArgument | EntitySelector |
| ArgumentVec3 | PositionArgument | Position | 
| ArgumentEnchantment | EnchantArgument | Enchantment |
| ArgumentItemStack | ItemArgument | ParsedItem |
| ArgumentParticle | ParticleArgument | Particle |
| ArgumentUUID | UUIDArgument | UUID |
| ArgumentDimension | WorldArgument | World |
| ArgumentTile | BlockArgument | ParsedBlock |
| ArgumentObjective | ObjectiveArgument | Objective|
| ArgumentTeam | TeamArgument | Team |

All of the inbuilt Grenadier types have 2 static methods, one which returns the class instance, for example, ObjectiveArgument has: ````ObjectiveArgument.objective();````. And a static method for getting the ArgumentType's type, for example ````ObjectiveArgument.getObjective(CommandContext context, String argumentname);````

Grenadier also provides three flexible ArgumentTypes for broader usage.
These are the EnumArgument, ArrayArgument and MapArgument.

## ArrayArgument
An ArrayArgument takes in an array of a specific argument type and parses into a collection of items.
It can be used with ````ArrayArgument.of(ArgumentType<T>) ````. As an example I'll use BlockArgument, with it, it would look like so: ````ArrayArgument.of(BlockArgument.block());````

In the executes method, you can use ````context.getArgument(argumentName, Collection.class);```` to get the collection returned by this type

## EnumArgument
This one takes in an enum class and parses input based on that class.
Using it is similar to the ArrayArgument, with ````EnumArgument.of(Class<T extends Enum<T>>);```` As an example I'll use the ChatColor enum. ````EnumArgument.of(ChatColor.class);```` .

And getting the return value is again simple, ````context.getArgument(argumentName, ChatColor.class);````
## MapArgument
A MapArgument takes in either a `Map<String, T>` or a `MapSupplier<T>` and parses inputs from the given string map keys.

Used with `MapArgument.of(Map<String, T>)` . As an example, I'll use a simple `Map<String, Integer>`:
````java
private static final Map<String, Integer> map; //The map we'll be using

static { //Make the map and add entries
	map = new HashMap<>();
	map.put("key1", 1);  
	map.put("key2", 11);  
	map.put("key3", 111);  
	map.put("key4", 1111);  
	map.put("key5", 11111);
}

@Override
protected void createCommand(BrigadierCommand command){
	command.then(argument("map", MapArgument.of(map))
		.executes(context -> {
			CommandSource source = context.getSource();
			int parsed = context.getArgument("map", Integer.class); //Class here is the same as map's value type

			source.sendMessage("result: " + parsed);
			return 0;
		})
	)
}
````
Now, whenever we type in "key1" into the command, we'll get a message saying "result: 1" in chat, and 11 in chat if we type "key2", and so on.