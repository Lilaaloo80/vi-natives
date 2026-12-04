---
ns: GRAPHICS
aliases: ["_REQUEST_FX_ASSET"]
confidence: rage.tools estimate low
---
## _REQUEST_GALLERY_PHOTO_TEXTURE

```c
// 0x38CDAD58BEC805F2
BOOL _REQUEST_GALLERY_PHOTO_TEXTURE(int handle, BOOL poolSelector);
```

Asks the engine to load an asset, identified by a hash and a pool selector, and returns whether the hash was found. Its only caller uses it on photo gallery handles, so the name is probably wrong.

### Behaviour (from the code, not run in the game)
- The handler looks the hash up in a table of known assets (the BOOL selects the pool; the selector is turned into a slot number). When found, it posts command 5 with the asset to the engine's command queue and returns the result; when not found it returns false and does nothing else.
- It does not use the current script thread.

### The only caller
The single call site (shared.cs:912862) is in a photo texture manager. It first checks `_DOES_LOCAL_PHOTO_EXIST(handle)`, then calls `_REQUEST_GALLERY_PHOTO_TEXTURE(handle, 1)`, then `_GET_STATUS_OF_GALLERY_PHOTO_TEXTURE(handle, 1)` and finally `_GET_GALLERY_PHOTO_TEXTURE_NAME(handle, 1)` to get a texture name. This is the sequence of requesting a local gallery photo to be transferred into a texture, with the second argument 1 on every call of the sequence. The release counterpart is called as `_0xC00942940C1601B1(handle, 1)`.

### Why it was not run
A valid handle needs a saved gallery photo and the related photo natives, which a test could not provide. A guessed hash would not prove anything.

### Uncertain
That this is about photos rather than particle effects is deduced from the single caller only. The meaning of the second argument (pool selector, here always 1) and of the return value (found and requested) comes from the code, not from a run.

## Parameters
* **handle**: Handle of the asset to request; in the only script use, a local photo handle checked with _DOES_LOCAL_PHOTO_EXIST.
* **poolSelector**: Selects the pool the handle is looked up in; the only script passes 1.

## Return value
True when the handle was found and the request was posted, false otherwise.

## Research
```json
{
 "rva": "0x03C11970",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "GRAPHICS::_REQUEST_GALLERY_PHOTO_TEXTURE",
 "estimate_confidence": "low",
 "estimate_evidence": "(id, BOOL)->BOOL: BOOL picks a type slot (0x400*(b+1)), the id is looked up in the 1478cce70 store; when found posts command 5 (load) to the queue. Script calls it when not yet loaded, then polls 0x3A44(id,1) for status. Photo noun guessed."
}
```
