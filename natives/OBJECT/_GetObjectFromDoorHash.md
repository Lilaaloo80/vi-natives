---
ns: OBJECT
confidence: rage.tools exe-behaviour-medium
---
## _GET_OBJECT_FROM_DOOR_HASH

```c
// 0x99F2649F4A35382E
Entity _GET_OBJECT_FROM_DOOR_HASH(int doorHash);
```

Returns the entity (object) of the door registered under a door hash, or a null entity when the door is not registered or not streamed in near the player.

### Behaviour

The handler takes the native lock and looks the hash up in the same door hash map as `_GET_DOOR_FROM_HASH`. If a door record exists, it reads the object index stored at offset 0x2C of the record, resolves it to the live game object, and turns it into a script entity handle (two cells, which is why the Lua result is an `Entity`). When there is no record, or no object is currently streamed in for the door, the result is zeroed.

### Observed in earlier tests

In a scan of 1954 door hash literals taken from the scripts, only `0x01A426C2` (60.9 m from the player, model `0xD7975CCC`) and `0x45DC1DAC` (104.1 m, model `0x7D46DDDB`) returned an entity for which `DoesEntityExist` was true; the other doors were not streamed in near the player.

### Why it is marked unsafe

That scan faulted in game (exception 0x80000003 at game+0x135F098, inside the door registry lock) and stopped all game scripts. The handler creates a script handle for the object, so a call on a bad record can fault while holding a game lock. The cause of the fault was not pinned down, and the native was not run again.

### Usage in scripts

Scripts call it with a literal door hash, then use the entity with `IS_ENTITY_ON_SCREEN`, `GET_ENTITY_COORDS`, or store it next to the door id from `_GET_DOOR_FROM_HASH`, for example `0xD295CF60` and `0x359D03B2`.

## Parameters
* **doorHash**: Hash under which the door was registered, the same value `_GET_DOOR_FROM_HASH` takes.

## Return value
The door's object entity, or a null entity when the door is not registered or not streamed in.

## Research
```json
{
 "rva": "0x03CD3160",
 "calls": 701,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "int arg -> hash map DAT_147c22890 (u32 -> u64 door id) -> door record (FUN_14135ee10/FUN_140686700) -> entity at record+0x2C -> script handle (FUN_1402a6520), returns Entity (2 cells); scripts call it and B8F4 (same int -> door id, fed to IS_DOOR_CLOSED as doorHash) with the same literal, then IS_ENTITY_ON_SCREEN/GET_ENTITY_COORDS on the result; 0xCE5A at 0x3CD3440 is the u64-id variant"
}
```
