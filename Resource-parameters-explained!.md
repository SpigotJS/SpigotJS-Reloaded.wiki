# resource.json

- `"name": "module name",`\* The name of the module.
- `"main": "script.js",`  This is where you declare the script that will be run on startup\*\*/executed on require.
- `"version": "1.0.0",` This is where you put the version of your module. 
- `"author": "your name",` You put your name here and people will know its from you.
- `"requires": [],`\* Here you put a list of other modules you want to run before your module. eg: `"requires": ["aModule", "aSecondModule"]`
- `"vars": {},`\* Here you declare any additional stuff you want imported into your modules main script. [[More about vars here](https://github.com/SpigotJS/SpigotJS-Reloaded/wiki/More-on-vars "More on Vars")]
- `"startup": true`\* This tells spigotjs whether to run the module on start-up/spigotjs reload


**Optional parameters, defaults will be assumed if not included.*

*\**See the startup parameter.*