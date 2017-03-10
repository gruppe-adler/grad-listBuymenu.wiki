## View Tracking Data
To view the tracking data, you have to be logged in as admin. Use the chatcommand `#lbmstats`.

[![](http://i.imgur.com/Q9CC15u.png)](https://youtu.be/dXMnrW1YPGE)

## grad_lbm_fnc_clearTrackingData
Clears the tracking data of a mission. This function has to be executed on server.

### Syntax
`[trackingTag] call grad_lbm_fnc_clearTrackingData`

| Parameter              | Explanation                                                                                |
|------------------------|--------------------------------------------------------------------------------------------|
| trackingTag (optional) | The tag that you want want to delete. Defaults to the tag of the currently loaded mission. |

### Example
```sqf
//clear data of current mission from server:
[] remoteExec ['grad_lbm_fnc_clearTrackingData',2,false]
```
