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

Grenadier also provides two flexible ArgumentTypes for broader usage.
These are the EnumArgument and ArrayArgument.

## ArrayArgument
An ArrayArgument takes in an array of a specific argument type and parses into a collection of items.
It can be used with ````ArrayArgument.of(ArgumentType<T>) ````. As an example I'll use BlockArgument, with it, it would look like so: ````ArrayArgument.of(BlockArgument.block());````

In the executes method, you can use ````context.getArgument(argumentName, Collection.class);```` to get the collection returned by this type

## EnumArgument
This one takes in an enum class and parses input based on that class.
Using it is similar to the ArrayArgument, with ````EnumArgument.of(Class<T extends Enum<T>>);```` As an example I'll use the ChatColor enum. ````EnumArgument.of(ChatColor.class);```` .

And getting the return value is again simple, ````context.getArgument(argumentName, ChatColor.class);````