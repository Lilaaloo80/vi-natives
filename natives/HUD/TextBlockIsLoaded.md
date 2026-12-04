---
ns: HUD
confidence: verified-medium
---
## TEXT_BLOCK_IS_LOADED

```c
// 0xDBAB40D05DCF1C47
BOOL TEXT_BLOCK_IS_LOADED(int textBlock);
```

Returns true when the text block (a GXT table identified by the hash of its name) is currently loaded, false when it is not loaded or does not exist.

### Behaviour
The parameter is the joaat hash of the text block name; a Lua string is hashed automatically. The handler looks the hash up in the text-block table and returns a boolean. The base block `global` reports true, a block that exists but was never requested (for example `cti_gen`) reports false, and unknown names and 0 report false. DoesTextBlockExist tells the two false cases apart.

### Usage in scripts
Scripts call TextBlockRequest(block), then wait until TextBlockIsLoaded(block) is true before using labels from it, and call TextBlockDelete(block) when done (only if it is still loaded). Several scripts also guard with `DoesTextBlockExist(block) && !TextBlockIsLoaded(block)` to wait for a block.

### Uncertain
The transition from not loaded to loaded after TextBlockRequest was not observed: from a console script, requesting `cti_gen`, `ie_stick` and `actc` (request returned true, re-requested every 300 frames) left them not loaded after 600 to 1500 frames. Requests may need to come from a game script, or those blocks may not stream in this state. Do not assume a request made from Lua completes.

## Parameters
* **textBlock**: Hash of the text block name (a Lua string is hashed automatically).

## Return value
true if the text block is loaded, false if it is not loaded or does not exist.

## Examples
Report whether a text block can be used

```lua
local function describe(textBlock)
    if not DoesTextBlockExist(textBlock) then
        return 'unknown'
    end
    return TextBlockIsLoaded(textBlock) and 'loaded' or 'not loaded'
end
print('global: ' .. describe('global'))
print('cti_gen: ' .. describe('cti_gen'))
print('missing: ' .. describe('no_such_block'))
```

## Research
```json
{
 "rva": "0x044CB350",
 "calls": 112,
 "arg_cells": 1,
 "return_cells": 1
}
```
