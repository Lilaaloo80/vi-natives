---
ns: MISC
confidence: verified-medium
---
## _REQUEST_OUTFIT_PRELOAD

```c
// 0xF2713A2FA9ED06EC
Entity _REQUEST_OUTFIT_PRELOAD(int outfitHash);
```

Starts loading the appearance of a stored outfit, given the hash the game knows it by, and returns a request handle to poll with _HAS_OUTFIT_REQUEST_LOADED and give back with _RELEASE_REQUEST_HANDLE.

### Handle
The result is a 12-byte request handle, which a vi-scripting script receives as an entity value: `handle.lo` and `handle.hi` are its two cells. The other request natives (`_HAS_OUTFIT_REQUEST_LOADED`, `_IS_META_PED_VARIATION_REQUEST_VALID`, `_RELEASE_REQUEST_HANDLE`) take it as two arguments, `lo` then `hi`; the entity value itself is refused by them.

A hash of 0 returns the null handle (`lo` is 0), which is reported as not valid. A real outfit hash returns a non-null handle that is valid straight away. Requesting the same hash twice gave the same handle both times, so a request is shared rather than duplicated.

### Loading
The call returns at once and the outfit loads in the background. The outfit of the character that is currently on screen reported loaded within the first poll; the other character's outfit (not loaded at the time) was still not loaded when polled right after the request. Poll `_HAS_OUTFIT_REQUEST_LOADED` with a `Wait` in the loop.

### Usage in scripts
Scripts call it with the outfit hash of the current character (one story script picks `0xFE484A45` for Jason and `0x80B1CF16` otherwise) or with a list of outfit hashes it keeps in its globals, and release them all when it ends. It only preloads: nothing is applied to a ped.

## Parameters
* **outfitHash**: Hash under which the game stores the outfit, such as 0x80B1CF16 or 0xFE484A45; 0 returns the null handle.

## Return value
A request handle made of two cells (read `lo` and `hi`); the null handle when the hash is 0.

## Examples
Preload an outfit and wait until it is loaded

```lua
local outfitHash = 0x80B1CF16
local request = RequestOutfitPreload(outfitHash)
local lo, hi = request.lo, request.hi
local loaded = false
for _ = 1, 100 do
    if HasOutfitRequestLoaded(lo, hi) then
        loaded = true
        break
    end
    Wait(50)
end
print(('Outfit %08X loaded: %s'):format(outfitHash, tostring(loaded)))
ReleaseRequestHandle(lo, hi)
```

## Research
```json
{
 "rva": "0x03E8F780",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 2,
 "estimate": "MISC::_REQUEST_OUTFIT_PRELOAD",
 "estimate_confidence": "low",
 "estimate_evidence": "hash 0 gives the null handle; else looks the outfit up (shared with _REQUEST_OUTFIT_NAMED) and creates a type-6 request, returning a 12-byte handle that 0x73D9 releases; scripts request several global outfit hashes"
}
```
