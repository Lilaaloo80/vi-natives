---
ns: PED
aliases: ["_IS_NAMED_ASSET_VALID"]
confidence: verified-medium
---
## _IS_META_PED_VARIATION_REQUEST_VALID

```c
// 0x9C41AE345C272F36
BOOL _IS_META_PED_VARIATION_REQUEST_VALID(Any handleIdAndToken, int handleKind);
```

Tells whether a 12-byte request handle, like the ones the appearance request natives give back, is one the game currently tracks and has marked as usable.

### The handle

A request handle is 12 bytes. The native takes it as two values: the first 8 bytes (a 32-bit request id in the low half, a 32-bit token in the high half) and the last 4 bytes, whose low 4 bits are the handle type. Types 1 and 3 look the request up by id and token; types 0 and 2 look it up by id alone (token taken as 0); type 4 first maps the id through another table. Higher bits of the last value are ignored for types 1 and 3.

A handle whose id is 0 is never valid and is answered without any lookup, which is why game scripts test the id before calling and why an empty handle is a safe argument.

### What it checks

The game keeps a table of live requests keyed by (id, token). The native returns true when the handle is in that table and the request's status byte (offset 0x38 of the entry) is not 0. Any other handle (unknown id, wrong token, released request) gives false. The table is shared by every kind of request that uses these handles, not only appearance requests: it held more than eighty entries in a running game with no outfit request of the script's own.

The status byte only held the values 1, 3, 7 and 15 in the entries seen, never 0, so a handle that is in the table is valid in practice.

### How scripts use it

Game scripts store the handle that an asynchronous `_REQUEST_OUTFIT_*` task finishes with, check it with this native, wait with `_HAS_OUTFIT_REQUEST_LOADED`, apply it with `_APPLY_INVENTORY_ITEM_TO_PED` and give it back with `_RELEASE_REQUEST_HANDLE`. A vi-scripting script cannot wait for those tasks, so it only ever holds handles read from memory or empty ones.

### Reading a handle from the table

With `Memory`, the table can be walked (game base + 0x7895A28 for the groups, + 0x7895A20 for their count; each group is 0x110 bytes: 16 control bytes, then 16 slots of id, token and entry pointer). Building the first value as `id | (token << 32)` and passing type 1 returns true for each entry read this way.

## Parameters
* **handleIdAndToken**: The first 8 bytes of the request handle: the request id in the low 32 bits and the token in the high 32 bits. 0 gives false.
* **handleKind**: The last 4 bytes of the request handle. Its low 4 bits are the handle type: 1 and 3 match on id and token, 0 and 2 on the id alone, 4 remaps the id first.

## Return value
true when the handle is in the game's table of live requests and its status byte is not 0, false for an empty, unknown or released handle.

## Examples
Check an empty appearance request handle

```lua
local function IsAppearanceRequestValid(firstCell, secondCell)
    return IsMetaPedVariationRequestValid(firstCell, secondCell)
end
local emptyHandleValid = IsAppearanceRequestValid(0, 0)
print(emptyHandleValid)
```

## Research
```json
{
 "rva": "0x03E8BFD0",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "12-byte request handle normalised (140b47170) and found in map 0x147895a28 under lock 0x147895a98 with entry +0x38 set; same map as _HAS_OUTFIT_REQUEST_LOADED/_RELEASE_OUTFIT_REQUEST, which scripts call when it is true | third blind reading agrees: _IS_META_PED_VARIATION_REQUEST_VALID"
}
```
