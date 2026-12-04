---
ns: VOLUME
confidence: corroborated
---
## DELETE_VOLUME

```c
// 0xA3B9C5ACBC079810
void DELETE_VOLUME(Volume volume);
```

Deletes the volume with the given handle.

### Handler
The handler takes the native lock and calls a helper that walks the global list of managers and calls virtual method +0xa8 on each one with the type 0x1A and the handle. It does not read the current script thread. What each manager does with that call (removing the volume, releasing its tag, detaching users) is not visible without following the virtual methods.

### Usage
Two script sites read: one checks `DOES_VOLUME_EXIST(volume)` before deleting (0x1B8BD131.cs:26909-26914); the other deletes when the saved handle is not 0 and then sets it to 0 (0x5CBDA7AE.cs:1288-1293).

### Not tested
No volume can be created from a vi-scripting script (`_CREATE_VOLUME_BY_HASH` faults without a game script), so there was nothing to delete; calling it with an invented handle was not tried. Behaviour on an unknown handle is not proven.

## Parameters
* **volume**: Handle of the volume to delete.

## Examples
Delete a volume if it still exists

```lua
if DoesVolumeExist(volume) then
    DeleteVolume(volume)
end
volume = 0
```

## Research
```json
{
 "rva": "0x04A80580",
 "calls": 318,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x43F867EF5C463A53 (DELETE_VOLUME)"
}
```
