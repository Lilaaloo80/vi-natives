---
ns: MAP
confidence: rage.tools iter1-high
---
## _CLEAR_BLIP

```c
// 0xD1E674FEFE46D735
BOOL _CLEAR_BLIP(Blip blip);
```

Detaches and frees the extra object a blip holds at a fixed field, returning true if there was one and false otherwise (including for handle 0). The blip itself is not removed.

### How it works (from the game code)
Handle 0 returns false without any lookup. Otherwise the blip is found through the current script's blip manager (0x1415446d0) and 0x142A57B80 checks the pointer stored at blip+0x128: if it is set, the object is removed from a hash set, freed and the field cleared, and the result is true; if it is empty the result is false. What that attached object is was not identified.

### Usage in scripts
There is a single call site, in a virtual method of a blip wrapper class in the shared script: it returns 0 unless the stored handle is non-zero and DoesBlipExist is true, otherwise it returns the result of this native.

### Observed
A test of ClearBlip(0) returned false. A non-zero handle was not tried: the blip lookup depends on the current game script context, which vi-scripting scripts do not have (a null blip manager already made BLIP_ADD_FOR_COORDS fault), so it was judged unsafe to run.

## Parameters
* **blip**: Blip handle. 0 returns false.

## Return value
true if the blip had an attached object that was cleared, false if the handle is 0, the blip was not found or it had nothing attached.

## Examples
Clear the extra data attached to a blip

```lua
if blip ~= 0 and DoesBlipExist(blip) then
    local cleared = ClearBlip(blip)
    print(cleared and 'Attached data cleared' or 'Nothing attached')
end
```

## Research
```json
{
 "rva": "0x044BCF00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x044BCF00->0x044f7bf0: exact RDR3 MAP::_CLEAR_BLIP match (BOOL(Blip)); resolves blip, clears +0x128 via 140c1c620/142a57d70 (shared with _CLEAR_BUDDY_BLIP). True C++ window is ChangeBlipScale..ClearLookAt (both SET_BLIP_SCALE & TASK_CLEAR_LOOK_AT are C++ bumps)."
}
```
