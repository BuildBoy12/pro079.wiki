# Aliases
To change aliases for the included commands (`.079 cops` instead of `.079 mtf`), go into the Exiled plugin config. In the plugins translation section, there will be an option to change it.

Make sure to check the rest of the translations and change them to match as well in order to minimize confusion.

# Translations
A guide for these can be found by clicking [Here](https://github.com/BuildBoy12/pro079/wiki).

# Pro079 Configs

All included `Modules` have configs that can be found by clicking [Here](https://github.com/BuildBoy12/pro079/wiki/Configs-for-Modules).

All included `Ultimates` have configs that can be found by clicking [Here](https://github.com/BuildBoy12/pro079/wiki/Configs-for-Ultimates).
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `suicide_command` | bool | true | Enables/disables a way for SCP-079 to suicide. You might want to disable this feature if you use lone-079. |
| `enable_tips` | bool | true | Enables use of the tips command, which displays information about how to use SCP=079 and this plugin. Can be edited in translations. |
| `enable_ultimates` | bool | false | Allows or disallows the loading of ultimate's. |
| `ultimate_level` | int | 4 | The minimum level to use ultimate's when enabled. |
| `enable_cassie_cooldown` | bool | true | Toggles the use of a cool-down on CASSIE commands.. |
| `cassie_cooldown` | int | 30 | The default cool-down for commands that use CASSIE (If it's below 4, it will never announce it to the SCP-079's) |
| `enable_spawn_broadcast` | bool | true | Enables the broadcast used when a 079 spawns. |
***
# API
This plugin features an API that can be referenced with `0Pro079.dll`, just like any other reference. As such, all modules and ultimate's will be disabled when this plugin is disabled or not included in the plugins directory. A template for creating commands and ultimate's can be found by clicking [Here](https://github.com/BuildBoy12/Pro079Template).