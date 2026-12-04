---
ns: ANIMSCENE
confidence: verified-descriptive
---
## IS_ENTITY_PLAYING_ANIM_SCENE

```c
// 0x44F20B4EC549384F
BOOL IS_ENTITY_PLAYING_ANIM_SCENE(Entity entity, AnimScene kinds, Entity scene);
```

Tells whether a ped is currently running a task driven by an anim scene, optionally for one specific scene.

### Parameters as read from the code
The handler resolves the entity (returns false if it does not resolve), then branches on the entity type (types 2, 3 and 4 are handled, anything else returns false). For a ped, `kinds` is a bit mask: each set bit looks up one task type in the ped's task tree (bit 0 type 1, bit 1 type 0x8D, bit 2 type 0x1BF, bit 3 a lookup in a second list, bit 4 type 0x72) and the result is true as soon as one of them is found. Scripts pass 31 (all bits) in about 420 of 500 sampled calls, 1 in 39.

`scene` is a two-cell handle. When it is empty (scripts pass `default(Cells2)`, from Lua `nil`) any scene counts; otherwise the task found must belong to that scene (comparison in 0x14162C450).

### What was tested
Only the false side: an idle player and a nearby parked vehicle returned false for the mask 31 and for each single bit 1, 2, 4, 8, 16 (the vehicle only for 31). No scene could be started from a vi-scripting script (`CREATE_ANIM_SCENE` binds the scene to a calling script), so the true result and the meaning of each bit were not observed; they come from the code only. The vehicle and object branches were not read.

## Parameters
* **entity**: The entity to check, normally a ped.
* **kinds**: Bit mask of anim scene task kinds to look for; scripts pass 31 for all of them.
* **scene**: Anim scene the task must belong to, or an empty handle (nil) for any scene.

## Return value
True if the entity runs a task of one of the selected kinds (and of the given scene, if one is given), false otherwise.

## Examples
Check whether the player is inside an anim scene

```lua
local ped = PlayerPedId()
local playing = IsEntityPlayingAnimScene(ped, 31, nil)
print(playing and 'The ped is in an anim scene' or 'The ped is not in an anim scene')
```

## Research
```json
{
 "rva": "0x03C0E450",
 "calls": 1913,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x3AB6C7B0BB0DF4B1 (IS_ENTITY_PLAYING_ANIM_SCENE)"
}
```
