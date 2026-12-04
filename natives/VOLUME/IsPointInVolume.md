---
ns: VOLUME
confidence: corroborated
---
## IS_POINT_IN_VOLUME

```c
// 0xEF3A3F140DA958AD
BOOL IS_POINT_IN_VOLUME(Volume volume, Vector3 point);
```

Returns true when a world position lies inside the given volume; false for an invalid or unknown volume handle.

### Handler
The handler takes the native lock and resolves the handle: -1 gives null at once, any other handle is resolved to an object and kept only if it passes a class check against 0x2A72C62B, otherwise null. A null volume gives false. For a live volume the handler calls virtual method +0xb0 of the volume with the 16-byte point and returns the result as a bool. The code does not read the current script thread, so it needs no game script.

### Handles
Scripts get the handle from the volume creation natives or from a tag lookup (the sampled calls pass a saved volume variable, or `_TAG_GET_VOLUME(hash)` for a volume placed in the map data), and test it against the position of the player or of an entity.

### Not tested
No run was possible: a volume cannot be created from a vi-scripting script (`_CREATE_VOLUME_BY_HASH` faults without a game script), a call of a related native faulted, and a probe over many handle values stopped the game from ticking, so the tool refuses to run it. The behaviour above is read from the code and from how scripts use it. Which kinds of volume (box, sphere, aggregate) it supports, and whether an aggregate volume forwards the test to its parts, is unknown.

## Parameters
* **volume**: Handle of the volume to test against, as returned by a volume creation native or `_TAG_GET_VOLUME`.
* **point**: World position to test.

## Return value
True if the point is inside the volume, false if it is outside or the handle is -1 or unknown.

## Examples
Check whether the player is inside a volume

```lua
local playerCoords = GetEntityCoords(PlayerPedId(), false)
if IsPointInVolume(volume, playerCoords) then
    print('The player is inside the volume')
end
```

## Research
```json
{
 "rva": "0x04A89530",
 "calls": 7220,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xF256A75210C5C0EB (IS_POINT_IN_VOLUME)"
}
```
