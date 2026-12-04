---
ns: ANIMSCENE
confidence: rage.tools exe-behaviour+list
---
## CREATE_ANIM_SCENE

```c
// 0x6E60C14FB1196778
Any CREATE_ANIM_SCENE(int sceneHash, Any flags, int playbackListHash, BOOL p3, BOOL p4);
```

Creates an anim scene object for the given scene name hash and binds it to the calling script; returns null on failure.

### Handler
The handler takes the native lock and runs a creation routine (0x144C0D090). It first runs the anim scene precondition check (0x141D7B380); if that fails the result is null. It then builds a creation request from the hash, the flags, the playback list hash and the first bool, creates the scene object (0x14179D200), and binds the new object to the calling script (0x143164770, the same binder `TAKE_OWNERSHIP_OF_ANIM_SCENE` uses). When both bools are true it also asks the current script thread whether creation is allowed (virtual call +0xE8) and returns null if not.

### Usage
Scripts call it with the hash of a scene name, flags such as 0, 4, 32, 512 or 544 (a bit field; the meaning of each bit is not established), a playback list hash that is 0 in nearly every sampled call, then `false, true`. The result is checked against null, filled with entities (`SetEntity`), loaded (`Load`) and registered with `_REGISTER_ANIM_SCENE_BY_NAME`. Scripts that find the scene already registered take it over instead (`_IS_ANIM_SCENE_REGISTERED` then `TAKE_OWNERSHIP_OF_ANIM_SCENE`).

### Not tested
Never run. The scene is bound to the calling script and no function in the sampled scripts deletes it besides releasing it through the script; a vi-scripting script has no game script, and the native faults seen for other natives that bind to the current script (volume creation) made it unsafe to try. What the two bools mean is not established (all sampled calls pass false, true).

## Parameters
* **sceneHash**: Hash of the anim scene name.
* **flags**: Creation flags; scripts pass 0, 4, 32, 512 or 544.
* **playbackListHash**: Hash of a playback list, 0 for none; nearly always 0 in scripts.
* **p3**: Unknown; scripts always pass false.
* **p4**: Unknown; scripts always pass true. When both bools are true the current script thread is consulted before the scene is created.

## Return value
The new anim scene object, or null if the scene could not be created.

## Examples
Create an anim scene and check it exists

```lua
local animScene = CreateAnimScene(sceneHash, 32, 0, false, true)
if animScene == nil then
    print('The anim scene could not be created')
    return
end
```

## Research
```json
{
 "rva": "0x04BF3120",
 "calls": 3540,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "(name hash, flags, hash, bool, bool) -> script object of type 0xC4C00828E4029999, which names-types resolves as AnimScene (141d7b380 checks the type, 14179d200 creates, 143164770 binds to the calling script, the same binder TAKE_OWNERSHIP_OF_ANIM_SCENE 873F uses); call shape (dict, 544, 0, 0, 1) is RDR2's CREATE_ANIM_SCENE(animDict, flags, playbackList, p3, p4); RDR2 name, free; once the suspect P"
}
```
