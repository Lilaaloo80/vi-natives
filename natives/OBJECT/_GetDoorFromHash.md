---
ns: OBJECT
confidence: verified-medium
---
## _GET_DOOR_FROM_HASH

```c
// 0xB8F41C8FCC445A9F
Any _GET_DOOR_FROM_HASH(int doorHash);
```

Looks up a registered door by its hash and returns the 64-bit door id that the other door natives take, or 0 when no door is registered under that hash.

### Behaviour

The argument is the door hash a script registered (a model or name hash such as `0x359D03B2`). The handler takes the native lock, looks the hash up in a global hash map and returns the door id stored there, without involving a script thread. The id is a full 64-bit value (it is negative when printed as a signed Lua integer) and is not derived from the hash: two different hashes gave unrelated bit patterns. The same hash returned the same id when called twice.

### Unregistered hashes

Earlier tests returned 0 for `0`, `1` and `12345`, which is the 'not registered' result. That result was not repeated here.

### Usage

Scripts pass the returned id straight to the door setters (`_SET_DOOR_FLAG_ENABLED`, `_0x395269F19E3F424E`) and compare it with the id of a door entity (`_GET_DOOR_FROM_ENTITY(entity) != _GET_DOOR_FROM_HASH(hash)`). Always call it with one known hash at a time: a loop over about 1950 hashes hit a fault in the door registry lock and stopped all game scripts.

## Parameters
* **doorHash**: Hash under which the door was registered.

## Return value
The 64-bit door id, or 0 when no door is registered under that hash.

## Examples
Resolve a door hash to its door id

```lua
local doorHash = 0x359D03B2
local doorId = GetDoorFromHash(doorHash)
if doorId ~= 0 then
    print(('Door %08X is registered with id %016X'):format(doorHash, doorId))
else
    print(('Door %08X is not registered'):format(doorHash))
end
```

## Research
```json
{
 "rva": "0x03CD1B00",
 "calls": 9823,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "bracket GET_CURRENT_TARGET_FOR_PED..GET_GAMEPLAY_CAM_COORD, prefix GET_; 0x143ce29d0 -> 0x143ce19d0: 0x14135f2e0 hash map 0x147c22890 -> handle, 0x1417ca600 object, returns obj+0x10 (1 cell); the result feeds IS_DOOR_CLOSED (148), 0xADC1 (392), 0xA1F2 (332); RDR GET_ENTITY_BY_DOORHASH takes 2 args and returns an entity, cells do not fit"
}
```
