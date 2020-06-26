## Creating the structure
SpigotJS has a **Resource-System**. Means, every script that you code has a own folder, and a **resource.json** that declares some basic information.

For this tutorial, we use **RESOURCENAME** as placeholder. Please replace it with the name of your choice.
1.  In your server directory should be a folder called *jsmodules/*. Inside that folder, create a folder called **RESOURCENAME**.
2. Inside **jsmodules/RESOURCENAME**, create a file called **resource.json**, fill this file with following contents:
```json
{
	"name": "RESOURCENAME",
	"main": "script.js",
	"version": "1.0.0",
	"author": "REPLACE_ME_WITH_YOUR_NAME",
        "requires": [],
	"vars": {},
	"startup": true
}
```
**Disclaimer: "name", "startup", "requires", and "vars" are optional and not needed**
3. As you probably see, we now need a file called **script.js** inside **jsmodules/RESOURCENAME**. You can name the file how you want, but it must be declared in the resource.json
4. In the newly created **script.js**, you can now start coding! Here is a small example:
```javascript
CommandManager.on("ping", function(command) {
	command.sender.sendMessage("Pong!");
});
```

Congratulations, you now created your first resource!