## Access Menu
To add the ACE-Interaction to open the buymenu, use `[object,buyables set,cargospace,vehiclespawn,shopname,action description,condition] call grad_lbm_fnc_addInteraction`:

| Parameter                     | Explanation                                                                                                                                                                                                            |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| object                        | Object - The object that the interaction will be attached to.                                                                                                                                                          |
| buyables set                  | String - The buyables set that this buymenu will get its items from.                                                                                                                                                   |
| cargospace                    | Object or PositionASL - An object with an inventory, that bought items will be placed in, in case player has no space. If position is used, items will be placed on the ground at position.                            |
| vehiclespawn                  | Object or Position - Bought vehicles and units will try to spawn here. Can be the same as parameter 0. If object is used, vehicles will spawn with a minimum distance to object (so use `getpos object` for helipads). |
| shopname (optional)           | String  - Name of this buymenu. Displayed in title bar. Default is empty.                                                                                                                                              |
| action description (optional) | String - Display name of this action. Default is "Buy Gear".                                                                                                                                                           |
| condition (optional)          | Code - Condition for the action to be displayed.                                                                                                                                                                       |
| position (optional)           | Position array, Position code or Selection Name - Position of interaction. Only relevant if custom action path is used.                                                                                                |
| distance (optional)           | Number - Interaction distance. Only relevant if custom action path is used.                                                                                                                                            |
| action path (optional)        | Array - ACE action path. Defaults to ["ACE_SelfActions"] or ["ACE_MainActions"]                                                                                                                                        |

## Add Funds
To add funds to a unit use `[unit,funds] call grad_lbm_fnc_addFunds`.  
This function has global effect. New funds total is returned.

| Parameter       | Explanation                                      |
|-----------------|--------------------------------------------------|
| unit            | Object - The unit whose funds to set.            |
| funds           | Number - The funds to add to the unit.           |

## Get Funds
To get the funds of a unit use `[unit] call grad_lbm_fnc_getFunds`.

| Parameter | Explanation                          |
|-----------|--------------------------------------|
| unit      | Object - The unit whose funds to get |

## Set Permission Level
To set a unit's permission level use `[unit, permissionLevel] call grad_lbm_fnc_setPermissionLevel`.  
This function has global effect. Unit will only be able to buy items of equal or lower permission level. If no permission level is set, unit has level 0.

| Parameter       | Explanation                                      |
|-----------------|--------------------------------------------------|
| unit            | Object - The unit whose permission level to set. |
| permissionLevel | Number - The permission level to set.            |

## View Tracking Data
To view the tracking data, you have to be logged in as admin. Use the chatcommand `#lbmstats`.

## Clear Tracking Data
To clear the tracking data of a mission use `[trackingTag] call grad_lbm_fnc_clearTrackingData`.
This function has to be executed on server.

| Parameter              | Explanation                                                                                |
|------------------------|--------------------------------------------------------------------------------------------|
| trackingTag (optional) | The tag that you want want to delete. Defaults to the tag of the currently loaded mission. |
