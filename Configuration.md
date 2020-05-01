Buyables are defined in your `description.ext`.
* CfgGradBuymenu
    * buyables set 1
        * category 1
            * item 1
            * item 2
            * ...
        * category 2
            * ...
    * buyables set 2
        * ...

## Module Attributes

| Option            | Explanation                                                                                                                                                                                                                         |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `vehicleMarkers`  | 0/1 - Sets if a 3D marker will be displayed on bought vehicles and units (optional). On by default.                                                                                                                                 |
| `permissionLevel` | Number - Sets permission level needed to be able to buy anything (optional). Default is 0.                                                                                                                                          |
| playersLoseMoneyOnDeath = 1;  | 1                 | (1/0) If disabled, players will keep their money across respawns and no money can be taken from player corpses. If [grad-moneyMenu](https://github.com/gruppe-adler/grad-moneyMenu) is used, the setting set in listbuymenu takes precedence.|
| `tracking`        | 0/1 - Sets if purchases will be tracked and saved in profileNamespace of server (optional). Default is 0.                                                                                                                           |
| `trackingTag`     | String - The tag that this missions tracking data will be saved under. Can be the same in two different missions to combine their data.                                                                                             |
| `trackingCleanup` | 0/1 - Sets if sets/categories/items that no longer exist in CfgGradBuymenu will be deleted from tracking data on mission start (optional). Useful if you have different missions that save under the same trackingTag Default is 1. |

## Buyables Set Attributes

| Option            | Explanation                                                                                                                         |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `vehicleMarkers`  | 0/1 - Overrides module setting for this set (optional).                                                                             |
| `permissionLevel` | Number - Sets permission level needed to be able to buy from this set. Overrides module permission level (optional).                |
| `tracking`        | 0/1 - Sets if purchases will be tracked and saved in profileNamespace of server (optional). Overrides module setting. Default is 0. |

## Category Attributes

| Option            | Explanation                                                                                                                               |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `kindOf`          | String - Sets type of category. (see below)                                                                                               |
| `displayName`     | String - Sets display name of category (optional). Category classname is used by default.                                                 |
| `description`     | String - Description of category (optional). Gets prepended to item descriptions.                                                         |
| `permissionLevel` | Number - Sets permission level needed to be able to buy from this category. Overrides buyables set permission level (optional).           |
| `spawnEmpty`      | 0/1 - Sets if vehicles of this category will spawn with empty inventory (optional). Off by default. Only available for type `"Vehicles"`  |
| `condition`       | String - Condition for this category to be displayed (optional).                                                                          |
| `tracking`        | 0/1 - Sets if purchases will be tracked and saved in profileNamespace of server (optional). Overrides buyables set setting. Default is 0. |

## Item Attributes

| Option            | Explanation                                                                                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `displayName`     | String - Sets display name of item. (optional, actual displayName of item is used if it has one)                                                                             |
| `description`     | String - Sets description of item. Supports structured text. (optional, for CfgWeapon items their short description is used)                                                 |
| `price`           | Number - Sets price of (one set of) this item.                                                                                                                               |
| `stock`           | Number - Sets total amount of this item that can be bought.                                                                                                                  |
| `amount`          | Number - Sets amount of this item that buyer gets per click of buy button (optional). Default is 1. Only available for type `"Items"` and `"Units"`.                         |
| `code`            | String - Sets code that is executed when item is bought (optional). (see below)                                                                                              |
| `picture`         | String - Path to custom picture for this item (optional). By default the UI picture, that most objects in Arma have, is used.                                                |
| `kindOf`          | String - Overrides category type for this item (optional).                                                                                                                   |
| `muzzleItem`      | String - Sets muzzle item (i.e. suppressor) that is included with this item (optional). Only available for type `"Weapons"`                                                  |
| `opticsItem`      | String - Sets optics item (i.e. red dot) that is included with this item (optional). Only available for type `"Weapons"`                                                     |
| `pointerItem`     | String - Sets pointer item (i.e. gunlight) that is included with this item (optional). Only available for type `"Weapons"`                                                   |
| `underbarrelItem` | String - Sets underbarrel item (i.e. bipod) that is included with this item (optional). Only available for type `"Weapons"`                                                  |
| `previewScale`    | Number - Sets scale factor for 3D object preview in case this item displays too small/big (optional). Only available for type `"Vehicles"`                                   |
| `permissionLevel` | Number - Sets permission level needed to be able to buy this item. Overrides category permission level (optional).                                                           |
| `spawnEmpty`      | 0/1 - Sets if this vehicle will spawn with empty inventory (optional). Overrides category setting. Only available for type `"Vehicles"`                                      |
| `vehicleInit`     | String - Variants and animations array in format "[variant,animations]". See [BIS_fnc_initVehicle](https://community.bistudio.com/wiki/BIS_fnc_initVehicle) for possible values (optional). Only available for type `"Vehicles"` |
| `condition`       | String - Condition for this item to be displayed (optional). Does *not* Override category condition.                                                                         |
| `tracking`        | 0/1 - Sets if purchases will be tracked and saved in profileNamespace of server (optional). Overrides category setting. Default is 0.                                        |

## Category Types
Because different types of items require different spawn routines, the type of a category needs to be defined. Available types are:
* `"Weapons"` (for any type of weapon - primary, handgun or launcher)
* `"Items"` (for any inventory item including magazines, grenades, etc.)
* `"Wearables"` (for uniforms, vests, backpacks, helmets)
* `"Vehicles"` (for cars, trucks, helicopters, tanks, etc.)
* `"Units"` (for AI units)
* `"Other"` (for anything else - nothing will spawn, only `code` will be called)

## Code
The script saved in `code` is called when an item is bought. It will be called on server and buyer. The passed parameters depend on item type.


| Type                                             | Passed Parameters                                    |
|--------------------------------------------------|------------------------------------------------------|
| `"Weapons"`, `"Items"`, `"Wearables"`, `"Other"` | [buyer, item class name]                             |
| `"Vehicles"`                                     | [buyer, vehicle class name, vehicle, spawn position] |
| `"Units"`                                        | [buyer, unit class name, group, spawn position]      |


## Example

```sqf
class CfgGradBuymenu {
    vehicleMarkers = 1;
    tracking = 1;
    trackingTag = "myMission";

    //buyables set:
    class AmericanStuff {

        //category:  
        class Weapons {
            kindOf = "Weapons";
            displayName = "Weapons";

            //items of this category:
            class rhs_weap_m240G {
                displayName = "M240G";
                description = "The M240 is a belt-fed, gas-operated general purpose machine gun firing the 7.62x51mm NATO cartridge.";
                price = 2500;
                stock = 5;
                opticsItem = "optic_Aco";
            };
        };

        class Units {
            displayname = "Units";
            kindOf = "Units";
            tracking = 0;

            class B_Soldier_SL_F {
                displayName = "NATO Squadleader (x3)";
                description = "This is a team of NATO squad leaders.";
                price = 3000;
                amount = 3;
                stock = 5;
                code = "{_x removeWeaponGlobal (primaryWeapon _x)} forEach units (_this select 2)";
            };
        };
    };

    //a different set of buyables
    class RussianStuff {        
        class Vehicles {
            displayName = "Vehicles";
            kindOf = "Vehicles";

            class C_Hatchback_01_sport_F {
                displayName = "Hatchback (Sport)";
                description = "This thing is quick";
                price = 4000;
                stock = 10;
                picture = "myPictureFolder\sportscar.paa";  //this item uses a custom picture
                code = "(_this select 2) setFuel 0.5";  //this car will spawn with half a tank of gas                
                spawnEmpty = true;
                vehicleInit = "['Orange',false]";
            };
        };

        class Items {
            displayName = "Items";
            kindOf = "Items";

            class ACE_fieldDressing {
                displayName = "Bandages (x10)";
                description = "10 simple bandages in sterile packaging.";
                amount = 10;
                price = 100;
                stock = 40;     //note that a total of 400 bandages can be bought (in sets of 10)
            };
        };
    };
};
```

## Next Page
Alright, configuration complete. Let's take a look at how to implement it in our mission.

[![](http://i.imgur.com/G0ZmvsF.png)](Implementation)
