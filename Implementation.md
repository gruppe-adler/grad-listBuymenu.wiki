To implement the Buymenu into our mission, we have several functions at our disposal.

<!-- TOC depthFrom:1 depthTo:2 withLinks:1 updateOnSave:0 orderedList:0 -->

- [grad_lbm_fnc_addInteraction](#grad_lbm_fnc_addinteraction)
- [grad_lbm_fnc_addFunds](#grad_lbm_fnc_addfunds)
- [grad_lbm_fnc_getFunds](#grad_lbm_fnc_getfunds)
- [grad_lbm_fnc_setPermissionLevel](#grad_lbm_fnc_setpermissionlevel)
- [grad_lbm_fnc_addStock](#grad_lbm_fnc_addstock)
- [grad_lbm_fnc_setStock](#grad_lbm_fnc_setstock)
- [grad_lbm_fnc_getStock](#grad_lbm_fnc_getstock)

<!-- /TOC -->

## grad_lbm_fnc_addInteraction
This function adds the Buymenu interaction to an object. This object can be anything, even the local `player` (in which case it will be a self-interaction).

### Syntax
`[object,buyables set,cargospace,vehiclespawn,shopname,action description,condition,position,distance,action path,account] call grad_lbm_fnc_addInteraction`

 Parameter                     | Explanation                                                                                                                                                                                                            
-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 object                        | Object - The object that the interaction will be attached to.                                                                                                                                                          
 buyables set                  | String - The buyables set that this buymenu will get its items from.                                                                                                                                                   
 cargospace                    | Object or PositionASL - An object with an inventory, that bought items will be placed in, in case player has no space. If position is used, items will be placed on the ground at position.                            
 vehiclespawn                  | Object or Position - Bought vehicles and units will try to spawn here. Can be the same as parameter 0. If object is used, vehicles will spawn with a minimum distance to object (so use `getpos object` for helipads).
 shopname (optional)           | String  - Name of this buymenu. Displayed in title bar. Default is empty.                                                                                                                                              
 action description (optional) | String - Display name of this action. Default is "Buy Gear".                                                                                                                                                           
 condition (optional)          | Code - Condition for the action to be displayed.                                                                                                                                                                       
 position (optional)           | Position array, Position code or Selection Name - Position of interaction. Only relevant if custom action path is used.                                                                                                
 distance (optional)           | Number - Interaction distance. Only relevant if custom action path is used.                                                                                                                                            
 action path (optional)        | Array - ACE action path. Defaults to ["ACE_SelfActions"] or ["ACE_MainActions"]
 account (optional)        | Side or Object - The account to buy things with. If this is of type Side, the global account of that side is used. Leave nil if player account is to be used.


### Example
Let's stick with the example that we used in [[Configuration]]. We have a vehicle called `aHumvee`, we have the buyables set `AmericanStuff` that we created, we want items to be placed into the Humvee if the buyer does not have enough space, we want vehicles to spawn on a nearby helipad called `aHelipad`, we want the store to be called `American Store`, we want the interaction to read `Buy American Things` and lastly we only want to allow BLUFOR players to be able to access the menu.

```sqf
//interaction for Americans:
[aHumvee,"AmericanStuff",aHumvee,aHelipad,"American Store","Buy American Things",{side player == WEST}] call grad_lbm_fnc_addInteraction;
```

## grad_lbm_fnc_addFunds
This function adds funds to a unit. You can use a negative value to detract from their funds. Funds will never go below 0. Effect is global, this can be executed anywhere.

### Syntax
`[account,funds] call grad_lbm_fnc_addFunds`

| Parameter | Explanation                                           |
|-----------|-------------------------------------------------------|
| account   | Object or Side - The unit or side whose funds to set. |
| funds     | Number - The funds to add to the unit.                |

### Example
```sqf
[player,5000] call grad_lbm_fnc_addFunds;
[WEST,2000] call grad_lbm_fnc_addFunds;
```

## grad_lbm_fnc_setFunds
This function sets funds of an account. Effect is global.

### Syntax
`[account,funds] call grad_lbm_fnc_setFunds`

| Parameter | Explanation                                           |
|-----------|-------------------------------------------------------|
| account   | Object or Side - The unit or side whose funds to set. |
| funds     | Number - The funds to add to the unit.                |

### Example
```sqf
[player,5000] call grad_lbm_fnc_setFunds;
[WEST,2000] call grad_lbm_fnc_setFunds;
```

## grad_lbm_fnc_getFunds
Gets the funds of a unit. Unit does not have to be local.

### Syntax
`[account] call grad_lbm_fnc_getFunds`

| Parameter | Explanation                                           |
|-----------|-------------------------------------------------------|
| account   | Object or Side - The unit or side whose funds to get. |

### Example
```sqf
_soldier1Funds = [soldier1] call grad_lbm_fnc_getFunds;
```

## grad_lbm_fnc_addStock
Adds stock to an item. Global effect. To avoid synchronization issues, execute on server only. Returns new stock or -1 if failed.

### Syntax
`[buyables set name, category name, item name, amount] call grad_lbm_fnc_addStock`

| Parameter         | Explanation                              |
|-------------------|------------------------------------------|
| buyables set name | String - Name of the buyables set.       |
| category name     | String - Name of the category.           |
| item name         | String - Classname of the item.          |
| amount            | Number - Amount to add to current stock. |

### Example
```sqf
_newBandagesStock = ["RussianStuff","Items","ACE_fieldDressing",10] call grad_lbm_fnc_addStock;
```

## grad_lbm_fnc_setStock
Sets stock of an item. Global effect. To avoid synchronization issues, execute on server only. Returns new stock or -1 if failed.

### Syntax
`[buyables set name, category name, item name, amount] call grad_lbm_fnc_setStock`

| Parameter         | Explanation                          |
|-------------------|--------------------------------------|
| buyables set name | String - Name of the buyables set.   |
| category name     | String - Name of the category.       |
| item name         | String - Classname of the item.      |
| amount            | Number - Amount to set the stock to. |

### Example
```sqf
_newBandagesStock = ["RussianStuff","Items","ACE_fieldDressing",10] call grad_lbm_fnc_setStock;
```

## grad_lbm_fnc_getStock
Returns stock of an item.

### Syntax
`[buyables set name, category name, item name] call grad_lbm_fnc_getStock`

| Parameter         | Explanation                        |
|-------------------|------------------------------------|
| buyables set name | String - Name of the buyables set. |
| category name     | String - Name of the category.     |
| item name         | String - Classname of the item.    |

### Example
```sqf
_currentStock = ["AmericanStuff","Weapons","rhs_weap_m240G"] call grad_lbm_fnc_getStock;
```

## grad_lbm_fnc_setPermissionLevel
Sets a units permission level. Unit will only be able to buy items of equal or lower permission level. If no permission level is set, unit has level 0. This function has global effect.

### Syntax
`[unit, permissionLevel] call grad_lbm_fnc_setPermissionLevel`

| Parameter       | Explanation                                      |
|-----------------|--------------------------------------------------|
| unit            | Object - The unit whose permission level to set. |
| permissionLevel | Number - The permission level to set.            |

### Example
```sqf
[commander, 20] call grad_lbm_fnc_setPermissionLevel;
[someGrunt, 2] call grad_lbm_fnc_setPermissionLevel;
```

## grad_lbm_fnc_getPermissionLevel
Gets a units permission level.

### Syntax
`[unit, permissionLevel] call grad_lbm_fnc_getPermissionLevel`

| Parameter       | Explanation                                      |
|-----------------|--------------------------------------------------|
| unit            | Object - The unit whose permission level to get. |

### Example
```sqf
[commander] call grad_lbm_fnc_getPermissionLevel;
[someGrunt] call grad_lbm_fnc_getPermissionLevel;
```

## Next Page
Now that we have the buymenu access in our mission, let's take a look at how to actually use it.

[![](http://i.imgur.com/G0ZmvsF.png)](Usage)
