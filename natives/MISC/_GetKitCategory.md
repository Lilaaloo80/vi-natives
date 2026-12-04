---
ns: MISC
confidence: verified-high
---
## _GET_KIT_CATEGORY

```c
// 0xDD880D8F2B9452E2
int _GET_KIT_CATEGORY(Hash kit);
```

Returns the category of a clothing or body kit, as the hash of the category name (for example joaat('shoes')), or 0 when the kit is not known.

### Notes

- The result is a 32-bit hash that Lua receives as a signed integer: mask it with `& 0xFFFFFFFF` before comparing it with `joaat(...)`, or a category above 0x7FFFFFFF (such as `shoes`) never matches.
- The category is the kit's own category: a kit worn by a character reports the same category as the one listed in the character's equipped kit data (heads, shoes, tankTops, shorts, hair and bodyshapeoverride were compared).
- Body shape kits use categories named `bodyshape` followed by a suffix, for example `bodyshapeoverride`.
- A hash that is not a kit gives 0.

## Parameters
* **kit**: The hash of the kit to look up.

## Return value
The hash of the kit's category name, or 0 when the kit does not exist.

## Examples
Tell whether a kit is a pair of shoes

```lua
local kit = 0xDC09F658
local category = GetKitCategory(kit) & 0xFFFFFFFF
local isShoes = category == joaat('shoes')
print(isShoes and 'This kit is a pair of shoes' or 'This kit is something else')
```

## Research
```json
{
 "rva": "0x03E862D0",
 "calls": 79,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "hash -> kit record (140065fb0, db 0) field +0x18, 0 when absent; field meaning unknown. | third blind reading agrees: _GET_KIT_CATEGORY"
}
```
