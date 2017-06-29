Label data can be uploaded to enhance the terrains uploaded to R3. Town, city, village, airport, dock labels can be overlaid onto the map to assist with AAR discussion and bearing.

![https://cl.ly/ik3r/r3-compare.jpg](https://cl.ly/ik3r/r3-compare.jpg)

## Exporting terrain label data

Getting the map label data is simple and requires no mods or existing missions to be loaded:

*The code below requires you are running CBA*

1. Create a new mission in the editor on your terrain of choice, place a unit and click play
2. After you have loaded into your character, press escape and `copy and paste` the following into the `Debug console` text area:

```
diag_log "R3 POI Finder | Init";

private _mapName = worldName;
private _data = "";
private _mapCenter = getArray (ConfigFile >> "CfgWorlds" >> _mapName >> "centerPosition");
private _mapSize = 2000000;

{
    private _poiType = _x;
    private _mapLocations = nearestLocations [_mapCenter, [_x], _mapSize];
    diag_log format["R3 POI Finder | Number of %1 locations: %2.", _poiType, count _mapLocations];

    {
        private _singlePoiData = format['{"label":"%1","type":"%2","x":%3,"y":%4}',
            text _x,
            toLower _poiType,
            getPos _x select 0, 
            getPos _x select 1
        ];

        private _seperator = if (_data == "") then { "" } else { "," };
        _data = [[_data, _singlePoiData], _seperator] call CBA_fnc_join;

    } forEach _mapLocations;

} forEach ["Name","NameLocal","NameVillage","NameCity","NameCityCapital","Airport","NameMarine","Strategic","StrongPointArea"];

copyToClipboard _data; 

diag_log "R3 POI Finder | All locations found and saved to clipboard";

null = [] spawn {
    hint "Finished! The data is in your clipboard, paste it into the R3 tiler website!";
    sleep 5;
    call BIS_fnc_endMission;
};
```

![debug ss](https://d3vv6lp55qjaqc.cloudfront.net/items/0c0T2O0q0b3a002c4444/Image%202017-01-12%20at%207.19.08%20PM.png?X-CloudApp-Visitor-Id=220295)

3. Press `LOCAL EXEC` and that's it! You will now have the label data on your clipboard
4. Go immediately to the [R3 tiling website](https://titanmods.xyz/r3/tiler) and paste the data into the box that appears after clicking `Missing town labels, add?` link next to your terrain

![https://cl.ly/ikYV/Screen%20Shot%202017-01-12%20at%2020.02.51.png](https://cl.ly/ikYV/Screen%20Shot%202017-01-12%20at%2020.02.51.png)