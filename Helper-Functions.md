The `JSON Config API` offers a set of helper functions for managing your configs.

## Terms

| Term | Meaning |
|------|---------|
| `config` | The complete configuration object with all settings (i.e. the `configValues` from the page before) |
| `key`/`*Key` | The field name from the config (i.e. the `string` from the page before) |
| `value` | The field value from the config (i.e. the `"Funkin"` from the page before) |

## Function References

| Function | Use |
|----------|-----|
| `saveConfig(config)` | Saves the given config values to disk. |
| `getConfig()` | Gets the entire configuration object. |
| `getConfigValue(key)`/`setConfigValue(key, value)` | Lets you get/set a basic value in the config. |
| `getArrayConfigValue(parentKey, index)`/`setArrayConfigValue(parentKey, index, value)` | Lets you get/set a value of an array field in the config. |
| `getNestedConfigValue(parentKey, childKey)`/`setNestedConfigValue(parentKey, index, value)` | Lets you get/set a value of a nested field in the config. |
| `getDeepConfigValue(keyPath)`/`setDeepConfigValue(keyPath, value)` | Lets you get/set a value of a field within other fields in the config. |
| `getPath()` | Gets the config path. |
| `getFilePath()`/`setFilePath()` | Lets you get/set the path of the config. |
| `getConfigID()`/`setConfigID(path)` | Lets you get/set the id of the config. |
| `getDefaultConfig()`/`setDefaultConfig(config)` | Lets you get/set the config object of the config. |