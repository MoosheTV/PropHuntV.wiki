Adding a custom map is a little more complex than adding a new character. This guide should teach you all of the values you need to edit for it to work.

All you need to do is edit the `config.json`, which has a `Maps` array. Here is an example one of the FIB Building:

```json
{
	"Name": "Pacific Standard Bank",
	"Size": 24,
	"BannedProps": [
		"v_ilev_bk_vaultdoor", "v_ilev_bk_door", "v_ilev_bk_door2", "hei_prop_bank_cctv_01",
		"hei_prop_hei_securitypanel", "hei_prop_hei_bankdoor_new", "prop_v_5_bclock",
		"prop_game_clock_01", "v_ilev_j2_door", "prop_ld_bankdoors_02"
	],
	"Hour": 12,
	"Bounds": [
		[229.0191, 218.3521], [232.5182, 210.9954], [276.0165, 195.0978],
		[298.9782,258.4947], [250.27, 276.5326]
	],
	"SpawnPoint": [235.0501, 216.9291, 106.2867],
	"MinZ": 85.0,
	"MaxZ": 115.0,
	"Weather": 0
},
```

This has a lot of data in it. However, here is each value broken down:

- **bold value == REQUIRED**
- *italics == Unused*
- Normal == Optional

| Key | Value | Example |
|-----|-------|:-------:|
| **Name** | The name of the map. This is primarily used internally, however may be used to display to the player in the future, so keep it human friendly. | Pacific Standard Bank |
| *Size* | **Unused**. The size of the map. This may be used to control how many players are required to be online for this map to be added to the rotation, however that is not currently implemented. | 24 |
| BannedProps | A list of props which players cannot select to copy. This is mainly to prevent invisible/bad bounding box props to be used as an unfair advantage. This can accept either a string (hash name), or an unsigned integer (object hash) | `["v_ilev_bk_vaultdoor", "prop_ld_bankdoors_02", 3117103977]` |
| Hour | This sets the hour of the time in the world. By default, this is 12. | 21 |
| Bounds | This is a 2-dimensional array which stored x/y coordinates of the bounds in the world. This is intended for maps out in the open. If this is undefined, no bounds will be used, and players will be able to roam wherever they'd like. |` [[229.0191, 218.3521], [232.5182, 210.9954], [276.0165, 195.0978], [298.9782,258.4947], [250.27, 276.5326]]` |
| **SpawnPoint** | The position the players will spawn in when the map starts. This is an array of 3 floats. | `[235.0501, 216.9291, 106.2867]` |
| MinZ | The minimum Z axis the player can descend to. This is to prevent people from falling through the world/noclipping and getting stuck forever. By default it's -300.0 | 85.0 |
| MaxZ | The maximum Z axis the player can ascend to. This is to prevent players from cheating out of bounds. By default it's 3000.0 | 115.0 |
| Weather | This is an index based on the ordinal of the [Weather enum](https://github.com/citizenfx/fivem/blob/master/code/client/clrcore/External/World.cs#L116). By default it is 0 (Clear) | 0 |
