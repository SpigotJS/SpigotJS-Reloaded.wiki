## Creating the structure
SpigotJS has a **Resource-System**. Means, every script that you code has a own folder, and a **resource.json** that declares some basic information.

For this tutorial, we use **RESOURCENAME** as placeholder. Please replace it with the name of your choice.
1.  In your server directory should be a folder called *scripts*. Inside that folder, create a folder called **RESOURCENAME**.
2. Inside **scripts/RESOURCENAME**, create a file called **resource.json**, fill this file with following contents:
```json
{
	"name": "RESOURCENAME", // this is the name that will be used in require(<module>)
	"main": "script.js", // main script that ruins when startup happens or when required
	"version": "1.0.0", // script version
	"author": "REPLACE_ME_WITH_YOUR_NAME", // thats you
        "requires": [], // list of other modules names that are required before this module runs
	"vars": { // additional variables, usually prefixed with "$" to signify additional argument
		"string": "i am a simple string",
		"jsCodeResult": "js:Math.round(3.14159)", // -> 3
		"int": 543,
		"dec": 543.382,
		"boolean": true
	},
	"startup": true // tel the plugin whether to run this module (script in main parameter) on startup
}
```
**Disclaimer: "name", "startup", "requires", and "vars" are optional and not needed**
3. As you propaply see, we now need a file called **script.js** inside **scripts/RESOURCENAME**. You can name the file how you want, but it must be declared in the resource.json
4. In the newly created **script.js**, you can now start coding! Here is a small example:
```javascript
CommandManager.on("ping", function(command) {
	command.sender.sendMessage("Pong!");
});
```

Congratulations, you now created your first resource!