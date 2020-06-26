# Additional Vars

The way spigotjs is coded, allows people to include default parameters/arguments into their script via **vars**. It is built in a recursive manner, meaning you can have an endless amount of included arguments, as well as sub-arguments of those provided arguments.

Ex:
```json
{
	...
	"vars": {
		"arg1": "hello there"
	}
	...
}
```
This makes it so you can at any time, use `arg1` as a variable inside your script, and it will already be defined.

Lets take a look at a more complicated example:
```json
resource.json
{
	...
	"vars": {
		"objectArg": {
			"hello": "thee",
			"numnum": 1,
			"subObject": {
				"anotherArgument": "wow",
				"recurse": { "a": { "b": { "c": { "d": "deep object here" } } } }
			},
			"thisWillBeAnArray": [1, 2, 3.14159, 4, 5, 6, 7, 8, 9, 10],
			"deepArray": [ [ "hello", "there", [ [0, true, 2, 3, 4] ] ], 2, 3, [ "wow" ], 5 ]
		} 
	}
	...
}
```
As you can see here, any number of different veriable types are accepted, all able to be accessed by: `objectArg.hello === "there", objectArg.subObject.anotherArgument === "wow", objectArg.depArray[0][2][0][1] === true`, but theres 1 type I didnt include: **Integrated code**. Yes you can integrate simple js code, to be the value of a *var*, making variables extremely dynamic, and useful in almost any case.

Ex:
```json
resource.json
{
	...
	"vars": {
		"codeResult": "js:1 + 1"
	}
	...
}
```

So here, as a result of prefixing a string with `js:` the variable codeResult inside your script, will then be the result of the code `1 + 1` or simply `2`, now this was just a simple example, lets try something a bit different:

```json
resource.json
{
	...
	"vars": {
		"Bukkit": "js:org.bukkit.Bukkit",
		"Materials": "js:org.bukkit.Materials",
		"Server": "js:org.bukkit.Bukkit.getServer()",
		"ConsoleSender": "js:org.bukkit.Bukkit.getServer().getConsoleSender()"
	}
	...
}
```
 Here we include some very important java instances/classes to a single variable, easily accessible within the main script. As such: `Server.getPlayer("player name")`, `Materials.DIAMOND`, etc etc.
 
 Now time to try it on your own, feel free to reference this page, or any other on the wiki for any needed assistance.