---
ns: MISC
confidence: verified-medium
---
## _GET_OUTFIT_TAG_HASHES

```c
// 0xEC3033DE5262205E
Any _GET_OUTFIT_TAG_HASHES(int tagHash);
```

Takes a tag hash and returns a script array of 32-bit hashes: the tag itself, followed by the tags it inherits from when the game's tag tree has a parent for it. Returns no array for 0.

The first element is always the hash that was passed. The game then follows the tag's parent links, one hash per level, and copies the chain into a new script array.

Every tag tried in the game had no parent, so the array held only the hash itself: outfit hashes, kit categories (`tankTops`, `hats`) and the tags that scripts test on worn items (`high_heels`, `scuba_gear`, `headphones`, `camera`, `style`, `pedappearance` and five more).

The array belongs to the game's scripts and is reclaimed soon after: read it in the same tick as the call, for example with `Memory.ReadScriptArray`. The native only reads data. The game's own code passes the hash of a tag chosen in a clothing menu and keeps the array to find the matching entry of that menu.

## Parameters
* **tagHash**: Hash of an outfit or clothing tag. 0 gives no array.

## Return value
A script array of 32-bit hashes (4 bytes per element) starting with tagHash, or 0 when tagHash is 0.

## Examples
Read the tag chain of a tag

```lua
local tagHash = 0x3F50F104
local result = GetOutfitTagHashes(tagHash)
local count, first, size = Memory.ReadScriptArray(result)
local hashes = {}
for i = 0, (count or 0) - 1 do
    hashes[#hashes + 1] = ('0x%08X'):format(string.unpack('<I4', Memory.ReadBytes(first + i * size, 4)))
end
print(table.concat(hashes, ' '))
```

## Research
```json
{
 "rva": "0x03E86B90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "estimate": "MISC::_GET_OUTFIT_TAG_HASHES",
 "estimate_confidence": "low",
 "estimate_evidence": "int -> record via 142b12ee0, then allocates a script array of type 0xfb9ed3d410edb0d9 and copies the record's hash list into it; gamemodes passes a HashString's hash and stores the array."
}
```
