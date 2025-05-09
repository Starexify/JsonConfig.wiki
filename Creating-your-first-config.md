## How to add it in your project

1. Download the latest release of the mod from the [**GitHub**](https://github.com/Starexify/JsonConfig) or [**GameBanana**]().
2. Extract the zip and place the extracted zip in your Friday Night Funkin' `mods` directory. Make sure the folder is named **`JsonConfig`** !

## Creating a config

Once you added **JSON Config API** in your mods folder now you can create a custom config, for that you need to initialize one in your own `Module`'s `new()` or `onCreate()` function like in this example:
```haxe
class Testing extends ScriptedModule {
    var config:JsonConfig;

    var configValues:Dynamic = {
        string: "Funkin",
        integer: 69
    };

    function new() {
        super("Testing");
    }

    override function onCreate(event:ScriptEvent) {
        config = new JsonConfig("modID", configValues);
    }
}
```

### ⚠️ IMPORTANT: Don't set `"modID"` as the id of the config, you should always use an unique id when setting your config up !

Now you will have a file in your Funkin' `config` folder and will look something like this:
```json
{
  "integer": 69,
  "string": "Funkin"
}
```

Now you just need to add the mod as dependency in your mod's `_polymod_meta.json` file using:
```json
{
<...>
  "dependencies": {
      "JsonConfig": ">=1.0.0"
  }
}
```

### ⚠️ IMPORTANT: Do NOT forget to include a link to this mod in the description of your mod so people know that they need it for it to load and work correctly !

&nbsp;

[![](https://img.shields.io/badge/«Getting_Started_with_JSON_Config_|_Previous-555?style=for-the-badge)](https://github.com/Starexify/JsonConfig/wiki/Getting-Started-with-JSON-Config-API)