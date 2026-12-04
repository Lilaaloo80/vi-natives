---
ns: ANIMSCENE
confidence: verified-descriptive
---
## _IS_ANIM_SCENE_REGISTERED

```c
// 0x900CAA52D9109732
BOOL _IS_ANIM_SCENE_REGISTERED(int sceneHash);
```

Tells whether an anim scene has been registered under the given name hash.

### Behaviour
After the anim scene precondition check, the handler looks the hash up in a global table that `_REGISTER_ANIM_SCENE_BY_NAME` fills (same lookup both natives use) and returns whether it is present. Scripts call it before `TAKE_OWNERSHIP_OF_ANIM_SCENE(hash)` and fall back to `CREATE_ANIM_SCENE` when it returns false (gamemodes.story000.cs:381589-381595).

### What was tested
Only the false side: the hashes 0, 0xB73C0783, 0xEC71C83C (taken from script calls) and joaat('int_bank_mcs1_bank_meeting') all returned false when no script had registered anything. The true result could not be produced from a vi-scripting script, because registering needs an AnimScene object created by `CREATE_ANIM_SCENE`, which binds the scene to a calling script. It comes from the code only.

## Parameters
* **sceneHash**: Hash of the name the anim scene was registered under.

## Return value
True if a scene is registered under that hash, false otherwise.

## Examples
Check whether an anim scene is registered

```lua
local sceneHash = 0xB73C0783
local registered = IsAnimSceneRegistered(sceneHash)
if registered then
    print('The anim scene is registered')
else
    print('The anim scene is not registered')
end
```

## Research
```json
{
 "rva": "0x04BF52F0",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "144c07980: anim-scene precondition 141d7b380, then 143158f80 = hash present in the map at 0x148002eb8, the same test _REGISTER_ANIM_SCENE_BY_NAME (144c04ad0) runs; scripts call TAKE_OWNERSHIP_OF_ANIM_SCENE(hash) when it returns true"
}
```
