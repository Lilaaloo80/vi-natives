---
ns: MAP
confidence: corroborated
---
## REMOVE_BLIP

```c
// 0xB8555AB50D3C3625
void REMOVE_BLIP(Any* blip);
```

Removes a blip and zeroes the variable that held its handle. The argument is a pointer to the handle, not the handle itself.

### How it works (from the game code)
The handler passes the pointer to 0x145E53300, which reads the handle from it, looks at the current script's context and removes the blip of type 0x10 with that handle: through the script's own blip manager when one exists, or through a separate removal routine when a flag in the script context (byte at +0x39F) is 1. The variable is set to 0 once the removal was issued (always when there is no manager or the context flag is 1; otherwise only when the manager reports success).

### Usage in scripts
Scripts call it as `if DoesBlipExist(blip) then RemoveBlip(blip) end` with the handle passed by reference, so the stored handle becomes 0 afterwards.

### Not tested in the game
The code reads the current script context without a null check, and vi-scripting scripts have no current game script, so a call from vi-scripting is expected to fault (the same missing context made BLIP_ADD_FOR_COORDS fault). It was therefore not run. The exact meaning of the context flag at +0x39F is unknown, and how the Lua binding passes the by-reference handle was not checked.

## Parameters
* **blip**: Pointer to the blip handle. The handle is read from it and replaced by 0 after the blip is removed.

## Examples
Remove a blip only if it still exists

```lua
local blip = GetBlipFromEntity(entity)
if DoesBlipExist(blip) then
    RemoveBlip(blip)
end
```

## Research
```json
{
 "rva": "0x044C2080",
 "calls": 2197,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xF2C3C9DA47AAA54A (REMOVE_BLIP)"
}
```
