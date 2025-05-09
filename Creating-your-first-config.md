## How to add it in your project

1. First you need to download the latest release of the mod from the [**GitHub**](https://github.com/Starexify/JsonConfig) or [**GameBanana**]() page.
2. Then just extract the zip and add it in your Friday Night Funkin's `mods` folder and name the folder **`JsonConfig`** if it's not named that way !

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
### ⚠️ IMPORTANT: Don't use `"modID"`, you have to use your own unique id when setting your config !

Now you just need to add the mod to dependencies in your mods `_polymod_meta.json` file like so:
```json
{
<...>
  "dependencies": {
      "JsonConfig": ">=1.0.0"
  }
}
```

&nbsp;

[![](https://img.shields.io/badge/«Getting_Started_with_JSON_Config_|_Previous-555?style=for-the-badge)](https://github.com/Starexify/JsonConfig/wiki/Getting-Started-with-JSON-Config-API)