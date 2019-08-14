### Structure of Components

The MMFW divides components into separate addons according to the [ace addon structure ](https://ace3mod.com/wiki/development/modularity-and-pbo-structure.html) which allows for a level of modular and additive component maintenance and contribution to the framework. 

The most basic structure of a MMFW component is the addon's `config.cpp`, `$PBOPREFIX$`, `CfgEventHandlers.hpp`, `script_component.hpp`, and neccessary XEH handler files, ie `XEH_PREP.hpp`, `XEH_preInit.sqf`, etc.

Functions introduced by a component are added through the `PREP` macro in `XEH_PREP.hpp` and stored in component\functions. Functions can be divided and differentiated from their component with the `PREPE` macro, which will assign the function to a separate component prefix and is stored in a separate folder. ie: `PREPE(Olsen,canLinkItem)` will assign the function as `MMFW_Olsen_fnc_canLinkItem` and look for it in `component\functions\olsen\fnc_canLinkItem.sqf`. Functions for 3den attributes are added with `PREPATTR` which will look for them in `component\functions\attributes\`

### Adding Module Settings

The MMFW has a module menu meant for modules with only a few settings. Module attribute categories are added to the module menu with the inclusion of a [component\Cfg3DEN.hpp](https://github.com/PiZZAD0X/MMFW/blob/master/addons/covermap/Cfg3DEN.hpp) file that defines the component categories to add to the module settings menu. The component settings are created in [component\cfg3den\modules\MenuName.hpp](https://github.com/PiZZAD0X/MMFW/blob/master/addons/covermap/cfg3den/Modules/CoverMap.hpp).

### Adding Entity Settings

Adding entity settings is done through the [component\Cfg3DEN.hpp](https://github.com/PiZZAD0X/MMFW/blob/master/addons/covermap/Cfg3DEN.hpp) file with the `class Object` entries. [Entity attribute categories](https://github.com/PiZZAD0X/MMFW/blob/master/addons/covermap/cfgAttributeCategories/Object.hpp) are created in the same way as module setting attributes and are stored in `component\cfgAttributeCategories\Object.hpp`.

### Creating Modules

Modules are added with [cfgVehicles.hpp](https://github.com/PiZZAD0X/MMFW/blob/master/addons/covermap/cfgVehicles.hpp) and their attributes are created directly inside the cfgVehicles entries. Their module function must point to a component function that can handle [3den and init eventhandler modes](https://github.com/PiZZAD0X/MMFW/blob/c0704d39bf09bc6a3ad0dcbf0d0362e4758721be/addons/covermap/functions/fnc_Module.sqf#L4). 

### Creating New Attributes/Controls

Please refer to the [BI documentation](https://community.bistudio.com/wiki/Eden_Editor:_Configuring_Attributes:_Controls#Edit). Attributes in MMFW are added through `Cfg3DEN`, stored in `component\cfgAttributes`, and their functions are defined in `XEH_PREP.hpp` using the `PREPATTR` macro. Attribute EH and functions should always pass their parameters immediately to a separate function, ie: `attributeLoad = QUOTE([ARR_3(_this,_value,_config)] call FUNC(AOModeAttribute_attr_load));` instead of handling the EH within the config entry as a string.
