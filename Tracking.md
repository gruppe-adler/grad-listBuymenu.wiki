## View Tracking Data
To view the tracking data, you have to be logged in as admin. Use the chatcommand `#lbmstats`.

[![](http://i.imgur.com/Q9CC15u.png)](https://youtu.be/dXMnrW1YPGE)

## grad_lbm_tracking_fnc_enableTracking
Enables/disables tracking during mission time. Overrides the config setting. Useful if you generally want tracking enabled (config setting), but have to turn it of sometimes for example to debug the mission. Function has global effect.

### Syntax
`[enable] call grad_lbm_tracking_fnc_enableTracking`

| Parameter | Explanation                        |
|-----------|------------------------------------|
| enable    | Bool - Enable or disable tracking. |

### Example
```sqf
[false] call grad_lbm_tracking_fnc_enableTracking;
```

## grad_lbm_tracking_fnc_deleteEntry
Deletes a specific buyables set or category or item from tracking data. This function has the be executed on the server.

### Syntax
`[entryPath,trackingTag] call grad_lbm_tracking_fnc_deleteEntry`

| Parameter              | Explanation                                                                                                                                                                                                                                                    |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| entryPath              | Array - The path to the entry that you want to delete. If this is just [buyables set], the whole set will be deleted. If this is [buyables set,category], the category will be deleted. If this is [buyables set,category,item], only the item will be deleted |
| trackingTag (optional) | String - The tag that you want want to delete an entry of. Defaults to the tag of the currently loaded mission.                                                                                                                                                |

### Example
```sqf
[["us_army","accessories","optic_LRPS"],"myTag] call grad_lbm_tracking_fnc_deleteEntry;
```

## grad_lbm_tracking_fnc_clearTrackingData
Clears the tracking data of a mission. This function has to be executed on the server.

### Syntax
`[trackingTag] call grad_lbm_tracking_fnc_clearTrackingData`

| Parameter              | Explanation                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| trackingTag (optional) | String - The tag that you want want to delete. Defaults to the tag of the currently loaded mission. |

### Example
```sqf
//clear data of current mission from server:
[] remoteExec ['grad_lbm_tracking_fnc_clearTrackingData',2,false]
```
