---
ns: MISC
confidence: rage.tools exe-ghidra-consensus-3
---
## _RESOLVE_OUTFIT_COLLECTION_FROM_PED

```c
// 0x18BF4B8DCC2DA693
int _RESOLVE_OUTFIT_COLLECTION_FROM_PED(Ped ped, int flags, Any hashes);
```

Builds an outfit collection from what a ped is currently wearing, optionally limited to a list of hashes, and returns the collection handle, or 0 when it could not be built.

### How scripts use it
A game-mode script calls it with a ped, the flags `3` (or `67`, that is `3 | 64`, when its caller asks for the extra behaviour) and an array of hashes it has gathered from two lists (duplicates removed), or `null` when both lists are empty. If the result is not 0 it hands it to a callback and, in the `67` case, passes it with the ped's inventory id to the native that turns a collection into inventory items. The returned value is a collection handle of the same kind as the one `_REQUEST_OUTFIT_COLLECTION` returns, so `_GET_ELEMENTS_OF_OUTFIT` reads it and `_RELEASE_OUTFIT_COLLECTION` gives it back.

### What the game does
The handler resolves the ped (an entity of two cells), copies the hash array into a de-duplicated list (zero hashes are skipped; the array is a script array whose count is at +8 and whose elements are 0x10 apart), then reads the ped's appearance component list and builds the collection from the components that match. It returns 0 whenever the ped cannot be resolved, has no appearance data, or nothing could be built.

### In the game
A call with the player's ped and with the partner ped, `nil` as the list and flags 0, 1, 3 and 67, returned 0 every time and created no collection. The conditions under which it returns a handle are therefore not established: scripts call it on peds of their own, created through the asynchronous ped natives that a vi-scripting script cannot wait for.

## Parameters
* **ped**: The ped whose current appearance is read.
* **flags**: Bit flags; scripts pass 3, or 67 (3 plus 64) for the variant that also registers the result as inventory items.
* **hashes**: A script array of hashes that limits what is taken from the ped, or null for no limit.

## Return value
The outfit collection handle, to release with _RELEASE_OUTFIT_COLLECTION, or 0 on failure.

## Research
```json
{
 "rva": "0x03E8FC80",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "resolves the ped, de-duplicates the array's hashes and calls 1427c65e0(&out, ped, flags, list) reading the ped's appearance; returns the resulting handle (0 on failure); one gamemodes call site checks it non-zero | third blind reading agrees: _RESOLVE_PED_OUTFIT_WITH_KITS"
}
```
